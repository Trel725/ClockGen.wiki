### Example 1: 
generation of clock signals 200KHz@TIM5 and 100KHz@TIM4 for 125 us, arbitrary signal on 4th pin of GPIOA. Please note how you could use standard Python control flow statements (like for-loop) to describe your program.

```python
timA = TIM("tim5")
timB = TIM("tim4")

timA.on_sync(200_000, 100)
timB.on_sync(100_000, 100)
timA.start_sync(100)

gp = GPIO("gpioa")

gp.on([4,], 110)
gp.off([4,], 140)

dt = 1
for i in range(10):
    gp.on([4,], 150+2*i*dt)
    gp.off([4,], 150+(2*i+1)*dt)

gp.on([4,], 200)
gp.off([4,], 203)
gp.on([4,], 205)

gp.off([4,], 225)
timA.off_sync(225)
timB.off_sync(225)
```
Result:
(timB is on channel 1, timA on channel 3, gp4 on channel 2)
![](https://github.com/Trel725/ClockGen/wiki//assets/DS4_QuickPrint4.png)