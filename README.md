//@version=5
indicator("Pinescriptr Lab", overlay=true)
fast = ta.sma(close, 9)
slow = ta.sma(close, 21)
longSignal  = ta.crossover(fast, slow)
shortSignal = ta.crossunder(fast, slow)
plotshape(longSignal,  title="Long",  style=shape.triangleup,   location=location.belowbar, size=size.tiny, text="L")
plotshape(shortSignal, title="Short", style=shape.triangledown, location=location.abovebar,  size=size.tiny, text="S")
