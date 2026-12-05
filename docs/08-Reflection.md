---
title: Reflection
---

## Lessons Learned

1. **Define the interface between boards early and write it down.** Our ribbon cable connections worked best once every pin had a written direction, signal type and meaning in a shared table. Early on, one board expected an active-low signal while the other sent active-high, and a written table would have caught that before any code was written.

2. **Keep board-to-board communication as simple as the design allows.** We originally planned UART between boards, but our signals only needed to say "do this now." Two plain digital lines were easier to code, test and debug than a serial protocol would have been.

3. **Breadboard and test in stages before the PCB arrives.** Building each subsystem one stage at a time (power first, then the main circuit, then the signal from the microcontroller) and measuring after each stage made it clear exactly where a problem was. When the PCBs arrived, we already trusted the circuits.

4. **Never leave an input pin floating.** When a ribbon cable is unplugged, the inputs on the other end are not connected to anything and can read random values. Pull-up or pull-down resistors give every input a known state, and we would add them from the start next time.

5. **Run the electrical and design rule checks early and often.** KiCad's ERC and DRC caught wiring mistakes, missing labels and wrong footprints that would have been much harder to find after milling. Custom symbols and footprints, like our Curiosity Nano symbol, also had to be checked carefully against the datasheet.

6. **Pick parts that match how the board will be built.** Since our boards were milled and hand-soldered, through-hole parts were much easier to assemble, inspect and replace than small surface-mount packages, even when a surface-mount part had better specifications on paper.

7. **The power budget is about more than current.** A linear regulator can have plenty of current capacity and still run close to its temperature limit, because it turns the extra input voltage into heat. Choosing a lower supply voltage was a simple way to reduce that heat.

8. **Design for debugging.** Test points, a debug LED, a test button and jumpers that isolate parts of the circuit made troubleshooting and our demos much faster. They took up a little board space but saved hours of work.

9. **Learn the lab equipment before you need it.** Many of our measurement problems came from oscilloscope settings, such as the trigger level or probe setting, and not from the circuit itself. Knowing how to set up the scope quickly made testing far less frustrating.

10. **Document and organize files as the project goes.** Keeping every image, source file and zip in the GitHub repository with clear file names made the final report much easier to put together than tracking down old links and files at the end of the semester.

## Recommendations for Future Students

1. Review basic circuit concepts, such as Ohm's law, voltage dividers, pull-up and pull-down resistors and decoupling capacitors, before the semester starts, because every subsystem uses them.
2. Learn the basics of KiCad early, especially how to make a custom symbol and footprint, since the schematic and PCB assignments come quickly.
3. Practice writing C for a microcontroller and learn how to set pins as inputs or outputs at the register level, because MCC does not always do exactly what your design needs.
4. Get comfortable with an oscilloscope and a multimeter, including setting the trigger and probe settings, so you can test your circuits on your own.
5. Learn Git, GitHub and Markdown before the first report is due, because every assignment is submitted as a GitHub Pages website.
