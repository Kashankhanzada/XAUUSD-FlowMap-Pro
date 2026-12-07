//@version=6
indicator("Gold FlowMap Pro — Bookmap-Style Chart Heatmap", shorttitle="Gold FlowMap Pro", overlay=true, max_boxes_count=500, max_lines_count=100, max_labels_count=100)

// ============================================================================
// IMPORTANT DATA LIMITATION
// ============================================================================
// This is a chart-based order-flow approximation. Pine Script indicators do
// not receive the complete historical Level-2 order book, so this script cannot
// reproduce true resting-liquidity, queue-position, spoofing, or cancellation
// history. It estimates directional pressure from OHLCV and lower-timeframe
// intrabars, then renders a professional price/volume heatmap.
// For the most meaningful results, use COMEX GC/MGC futures with reliable
// exchange volume. Spot XAUUSD volume is usually broker-specific tick volume.
// ============================================================================

// ----------------------------- Inputs ---------------------------------------
groupCore = "Core Heatmap"
lookback = input.int(120, "Profile lookback bars", minval=20, maxval=500, group=groupCore)
bins = input.int(48, "Price bins", minval=12, maxval=120, group=groupCore)
profileWidth = input.int(36, "Heatmap width (bars)", minval=10, maxval=100, group=groupCore)
sourceMode = input.string("Intrabar when available", "Pressure source", options=["Intrabar when available", "Candle estimate only"], group=groupCore)
lowerTf = input.timeframe("1", "Lower timeframe for pressure", group=groupCore)
heatmapMode = input.string("Total volume", "Heatmap intensity", options=["Total volume", "Buy volume", "Sell volume", "Delta magnitude"], group=groupCore)
useLogScale = input.bool(false, "Use logarithmic intensity", group=groupCore)

// Profile calculations
groupProfile = "Profile Levels"
showPOC = input.bool(true, "Show POC", group=groupProfile)
showValueArea = input.bool(true, "Show value area", group=groupProfile)
valueAreaPct = input.float(70.0, "Value area %", minval=50, maxval=95, step=1, group=groupProfile)
showHVN = input.bool(true, "Show HVN/LVN markers", group=groupProfile)
hvnThreshold = input.float(1.50, "HVN threshold × average bin", minval=1.05, maxval=5, step=0.05, group=groupProfile)
lvnThreshold = input.float(0.35, "LVN threshold × average bin", minval=0.05, maxval=0.95, step=0.05, group=groupProfile)

// Zones and signals
groupSignals = "Flow Signals"
showZones = input.bool(true, "Show absorption-style zones", group=groupSignals)
zoneLookback = input.int(30, "Zone reference lookback", minval=5, maxval=100, group=groupSignals)
absorptionFactor = input.float(1.80, "Absorption volume × average", minval=1.0, maxval=5.0, step=0.05, group=groupSignals)
wickFactor = input.float(0.45, "Wick/range factor", minval=0.1, maxval=0.9, step=0.05, group=groupSignals)
deltaThreshold = input.float(0.60, "Strong delta threshold", minval=0.1, maxval=1.0, step=0.05, group=groupSignals)
showSignals = input.bool(true, "Show pressure markers", group=groupSignals)

// Display
groupDisplay = "Display"
showCandleTint = input.bool(true, "Tint candles by pressure", group=groupDisplay)
showDeltaPanel = input.bool(true, "Show delta ribbon", group=groupDisplay)
showLabels = input.bool(true, "Show profile labels", group=groupDisplay)
showStats = input.bool(true, "Show statistics table", group=groupDisplay)
colorTheme = input.string("Professional dark", "Color theme", options=["Professional dark", "Classic green/red"], group=groupDisplay)

// ----------------------------- Colors ---------------------------------------
color buyCol = colorTheme == "Professional dark" ? color.rgb(0, 210, 170) : color.rgb(0, 180, 80)
color sellCol = colorTheme == "Professional dark" ? color.rgb(245, 75, 105) : color.rgb(220, 40, 40)
color neutralCol = color.rgb(120, 140, 165)
color pocCol = color.rgb(255, 205, 70)
color vaCol = color.rgb(120, 170, 255)
color bgCol = color.rgb(14, 19, 28)

// ----------------------------- Helpers --------------------------------------
f_clamp(float x, float lo, float hi) => math.max(lo, math.min(hi, x))
f_safeDiv(float a, float b) => b == 0.0 ? 0.0 : a / b
f_pressure(float o, float h, float l, float c, float v) =>
    float r = math.max(h - l, syminfo.mintick)
    // Close-location pressure: close near high implies buying, near low selling.
    float closePressure = f_clamp((c - l) / r * 2.0 - 1.0, -1.0, 1.0)
    // Body pressure reduces the effect of doji candles.
    float bodyPressure = f_clamp((c - o) / r * 2.0, -1.0, 1.0)
    float p = f_clamp(closePressure * 0.65 + bodyPressure * 0.35, -1.0, 1.0)
    [v * math.max(p, 0), v * math.max(-p, 0), v * p]

// ---------------------- Lower-timeframe pressure ----------------------------
// Arrays are returned from request.security_lower_tf and aggregated on each bar.
[ltBuy, ltSell, ltDelta] = request.security_lower_tf(syminfo.tickerid, lowerTf, f_pressure(open, high, low, close, volume))
float buyVol = 0.0
float sellVol = 0.0
float deltaVol = 0.0
if sourceMode == "Intrabar when available" and array.size(ltBuy) > 0
    for i = 0 to array.size(ltBuy) - 1
        buyVol += array.get(ltBuy, i)
        sellVol += array.get(ltSell, i)
        deltaVol += array.get(ltDelta, i)
else
    [b0, s0, d0] = f_pressure(open, high, low, close, volume)
    buyVol := b0
    sellVol := s0
    deltaVol := d0

float totalVol = math.max(buyVol + sellVol, volume)
float deltaRatio = f_safeDiv(deltaVol, totalVol)
float avgVol = ta.sma(totalVol, zoneLookback)

// ---------------------- Rolling price profile -------------------------------
var array<float> totalBins = array.new_float()
var array<float> buyBins = array.new_float()
var array<float> sellBins = array.new_float()
var array<box> heatBoxes = array.new_box()
var line pocLine = na
var line vahLine = na
var line valLine = na
var label pocLabel = na
var label vahLabel = na
var label valLabel = na

float hiProfile = ta.highest(high, lookback)
float loProfile = ta.lowest(low, lookback)
float span = math.max(hiProfile - loProfile, syminfo.mintick * bins)
float step = span / bins

// Rebuild the profile only on the last visible/realtime bar. This keeps the
// drawing objects bounded and avoids creating an object for every historical bar.
if barstate.islast
    array.clear(totalBins)
    array.clear(buyBins)
    array.clear(sellBins)
    for b = 0 to bins - 1
        array.push(totalBins, 0.0)
        array.push(buyBins, 0.0)
        array.push(sellBins, 0.0)

    // Allocate each historical candle's volume to the bins intersecting its range.
    // Volume is distributed evenly across intersecting bins to avoid assigning
    // the entire candle to its close and to produce a stable profile.
    for n = 0 to lookback - 1
        if not na(high[n]) and not na(low[n]) and not na(volume[n])
            float barRange = math.max(high[n] - low[n], syminfo.mintick)
            int firstBin = int(f_clamp(math.floor((low[n] - loProfile) / step), 0, bins - 1))
            int lastBin = int(f_clamp(math.floor((high[n] - loProfile) / step), 0, bins - 1))
            int touched = math.max(lastBin - firstBin + 1, 1)
            float nBuy = buyVol[n]
            float nSell = sellVol[n]
            // If an older bar has no lower-TF series value, use its candle estimate.
            if na(nBuy) or na(nSell)
                [fallbackBuy, fallbackSell, _fallbackDelta] = f_pressure(open[n], high[n], low[n], close[n], volume[n])
                nBuy := fallbackBuy
                nSell := fallbackSell
            for b = firstBin to lastBin
                float addBuy = nBuy / touched
                float addSell = nSell / touched
                array.set(buyBins, b, array.get(buyBins, b) + addBuy)
                array.set(sellBins, b, array.get(sellBins, b) + addSell)
                array.set(totalBins, b, array.get(totalBins, b) + addBuy + addSell)

    // Find maximum bin and value-area seed.
    float maxBinVol = 0.0
    int pocIndex = 0
    float profileSum = 0.0
    for b = 0 to bins - 1
        float bv = array.get(totalBins, b)
        profileSum += bv
        if bv > maxBinVol
            maxBinVol := bv
            pocIndex := b

    // Draw value-area expansion from POC toward the larger neighboring bin.
    float targetVA = profileSum * valueAreaPct / 100.0
    float vaAccum = maxBinVol
    int vaLow = pocIndex
    int vaHigh = pocIndex
    while vaAccum < targetVA and (vaLow > 0 or vaHigh < bins - 1)
        float below = vaLow > 0 ? array.get(totalBins, vaLow - 1) : -1.0
        float above = vaHigh < bins - 1 ? array.get(totalBins, vaHigh + 1) : -1.0
        if above >= below and vaHigh < bins - 1
            vaHigh += 1
            vaAccum += array.get(totalBins, vaHigh)
        else if vaLow > 0
            vaLow -= 1
            vaAccum += array.get(totalBins, vaLow)
        else
            break

    float pocPrice = loProfile + (pocIndex + 0.5) * step
    float vahPrice = loProfile + (vaHigh + 1.0) * step
    float valPrice = loProfile + vaLow * step

    // Delete previous heatmap objects before redrawing the current profile.
    if array.size(heatBoxes) > 0
        for bx = 0 to array.size(heatBoxes) - 1
            box.delete(array.get(heatBoxes, bx))
    array.clear(heatBoxes)

    float meanBin = f_safeDiv(profileSum, bins)
    float maxIntensity = 0.0
    for b = 0 to bins - 1
        float raw = switch heatmapMode
            "Buy volume" => array.get(buyBins, b)
            "Sell volume" => array.get(sellBins, b)
            "Delta magnitude" => math.abs(array.get(buyBins, b) - array.get(sellBins, b))
            => array.get(totalBins, b)
        maxIntensity := math.max(maxIntensity, raw)

    int leftX = math.max(0, bar_index - profileWidth)
    int rightX = bar_index + 1
    for b = 0 to bins - 1
        float raw = switch heatmapMode
            "Buy volume" => array.get(buyBins, b)
            "Sell volume" => array.get(sellBins, b)
            "Delta magnitude" => math.abs(array.get(buyBins, b) - array.get(sellBins, b))
            => array.get(totalBins, b)
        float normalized = f_safeDiv(raw, maxIntensity)
        normalized := useLogScale ? f_safeDiv(math.log(1.0 + normalized * 100.0), math.log(101.0)) : normalized
        int width = int(math.round(normalized * profileWidth))
        int x1 = math.max(leftX, rightX - math.max(width, 1))
        float top = loProfile + (b + 1.0) * step
        float bottom = loProfile + b * step
        float sideDelta = array.get(buyBins, b) - array.get(sellBins, b)
        color base = heatmapMode == "Sell volume" ? sellCol : heatmapMode == "Buy volume" ? buyCol : sideDelta >= 0 ? buyCol : sellCol
        int alpha = 92 - int(math.round(normalized * 72.0))
        array.push(heatBoxes, box.new(x1, top, rightX, bottom, bgcolor=color.new(base, alpha), border_color=color.new(base, 100)))

    // Replace profile lines and labels.
    if not na(pocLine)
        line.delete(pocLine)
    if not na(vahLine)
        line.delete(vahLine)
    if not na(valLine)
        line.delete(valLine)
    if not na(pocLabel)
        label.delete(pocLabel)
    if not na(vahLabel)
        label.delete(vahLabel)
    if not na(valLabel)
        label.delete(valLabel)

    if showPOC
        pocLine := line.new(leftX, pocPrice, rightX, pocPrice, color=pocCol, width=2, style=line.style_solid)
        if showLabels
            pocLabel := label.new(rightX, pocPrice, " POC " + str.tostring(pocPrice, format.mintick), style=label.style_label_left, textcolor=color.black, color=pocCol, size=size.small)
    if showValueArea
        vahLine := line.new(leftX, vahPrice, rightX, vahPrice, color=vaCol, width=1, style=line.style_dashed)
        valLine := line.new(leftX, valPrice, rightX, valPrice, color=vaCol, width=1, style=line.style_dashed)
        if showLabels
            vahLabel := label.new(rightX, vahPrice, " VAH " + str.tostring(vahPrice, format.mintick), style=label.style_label_left, textcolor=color.white, color=color.new(vaCol, 15), size=size.tiny)
            valLabel := label.new(rightX, valPrice, " VAL " + str.tostring(valPrice, format.mintick), style=label.style_label_left, textcolor=color.white, color=color.new(vaCol, 15), size=size.tiny)

// --------------------- Candle pressure tint ---------------------------------
color candleColor = deltaRatio >= deltaThreshold ? color.new(buyCol, 0) : deltaRatio <= -deltaThreshold ? color.new(sellCol, 0) : color.new(neutralCol, 55)
barcolor(showCandleTint ? candleColor : na)

// --------------------- Delta ribbon -----------------------------------------
plot(showDeltaPanel ? deltaRatio : na, "Normalized delta", style=plot.style_columns, color=deltaRatio >= 0 ? color.new(buyCol, 35) : color.new(sellCol, 35), histbase=0, display=display.pane)
plot(showDeltaPanel ? deltaThreshold : na, "Positive delta threshold", color=color.new(buyCol, 70), display=display.pane)
plot(showDeltaPanel ? -deltaThreshold : na, "Negative delta threshold", color=color.new(sellCol, 70), display=display.pane)

// --------------------- Absorption-style zones -------------------------------
float candleRange = math.max(high - low, syminfo.mintick)
float upperWick = high - math.max(open, close)
float lowerWick = math.min(open, close) - low
bool highActivity = totalVol > nz(avgVol, totalVol) * absorptionFactor
bool sellAbsorption = showZones and highActivity and deltaRatio < -deltaThreshold and upperWick / candleRange >= wickFactor
bool buyAbsorption = showZones and highActivity and deltaRatio > deltaThreshold and lowerWick / candleRange >= wickFactor
bgcolor(sellAbsorption ? color.new(sellCol, 86) : buyAbsorption ? color.new(buyCol, 86) : na, title="Absorption-style background")
plotshape(showSignals and buyAbsorption, title="Buy absorption", style=shape.triangleup, location=location.belowbar, color=buyCol, size=size.tiny, text="ABS")
plotshape(showSignals and sellAbsorption, title="Sell absorption", style=shape.triangledown, location=location.abovebar, color=sellCol, size=size.tiny, text="ABS")

// --------------------- HVN/LVN proxy markers --------------------------------
float rollingProfileAverage = ta.sma(totalVol, lookback)
bool hvnBar = totalVol > nz(rollingProfileAverage, totalVol) * hvnThreshold
bool lvnBar = totalVol < nz(rollingProfileAverage, totalVol) * lvnThreshold
plotshape(showHVN and hvnBar, title="High activity node proxy", style=shape.circle, location=location.bottom, color=color.new(pocCol, 15), size=size.tiny)
plotshape(showHVN and lvnBar, title="Low activity node proxy", style=shape.circle, location=location.bottom, color=color.new(vaCol, 40), size=size.tiny)

// --------------------- Statistics table -------------------------------------
var table stats = table.new(position.top_right, 2, 8, border_width=1, frame_color=color.new(color.white, 80), bgcolor=color.new(bgCol, 8))
if barstate.islast and showStats
    table.cell(stats, 0, 0, "GOLD FLOWMAP", text_color=pocCol, bgcolor=color.new(bgCol, 0), text_size=size.small)
    table.cell(stats, 1, 0, "PRO", text_color=color.white, bgcolor=color.new(bgCol, 0), text_size=size.small)
    table.cell(stats, 0, 1, "Pressure", text_color=color.silver, text_size=size.tiny)
    table.cell(stats, 1, 1, str.tostring(deltaRatio * 100.0, "#.0") + "%", text_color=deltaRatio >= 0 ? buyCol : sellCol, text_size=size.tiny)
    table.cell(stats, 0, 2, "Buy volume", text_color=color.silver, text_size=size.tiny)
    table.cell(stats, 1, 2, str.tostring(buyVol, format.volume), text_color=buyCol, text_size=size.tiny)
    table.cell(stats, 0, 3, "Sell volume", text_color=color.silver, text_size=size.tiny)
    table.cell(stats, 1, 3, str.tostring(sellVol, format.volume), text_color=sellCol, text_size=size.tiny)
    table.cell(stats, 0, 4, "Delta", text_color=color.silver, text_size=size.tiny)
    table.cell(stats, 1, 4, str.tostring(deltaVol, format.volume), text_color=deltaVol >= 0 ? buyCol : sellCol, text_size=size.tiny)
    table.cell(stats, 0, 5, "Activity", text_color=color.silver, text_size=size.tiny)
    table.cell(stats, 1, 5, highActivity ? "HIGH" : "NORMAL", text_color=highActivity ? pocCol : color.silver, text_size=size.tiny)
    table.cell(stats, 0, 6, "Source", text_color=color.silver, text_size=size.tiny)
    table.cell(stats, 1, 6, sourceMode == "Intrabar when available" ? lowerTf + " TF" : "Candle", text_color=color.white, text_size=size.tiny)
    table.cell(stats, 0, 7, "Warning", text_color=color.silver, text_size=size.tiny)
    table.cell(stats, 1, 7, "Not true L2", text_color=color.orange, text_size=size.tiny)

// --------------------- Alerts -----------------------------------------------
alertcondition(ta.crossover(deltaRatio, deltaThreshold), "Strong buying pressure", "Gold FlowMap: strong buying pressure on {{ticker}} at {{close}}")
alertcondition(ta.crossunder(deltaRatio, -deltaThreshold), "Strong selling pressure", "Gold FlowMap: strong selling pressure on {{ticker}} at {{close}}")
alertcondition(buyAbsorption, "Buy absorption proxy", "Gold FlowMap: buy-absorption proxy on {{ticker}} at {{close}}")
alertcondition(sellAbsorption, "Sell absorption proxy", "Gold FlowMap: sell-absorption proxy on {{ticker}} at {{close}}")
alertcondition(hvnBar, "High activity node proxy", "Gold FlowMap: high-activity node proxy on {{ticker}} at {{close}}")

// ============================================================================
// HOW TO USE
// 1. Add to a GC/MGC chart. Use a 1-minute lower timeframe where permitted.
// 2. Start with 120 lookback bars and 48 bins; raise gradually for more detail.
// 3. POC = highest-volume price; VAH/VAL = value-area boundaries.
// 4. Bright profile regions show concentrated estimated activity, not resting L2.
// 5. ABS markers are absorption-style proxies, not guaranteed reversals.
// 6. Validate on replay and paper trading before considering live execution.
// ============================================================================
