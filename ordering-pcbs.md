PCBs can be ordered from a number of manufacturers. Manufacturers vary widely in terms of ease-of-use, quality, turnaround time, and price.

When ordering PCBs from a manufacturer you just need...
* Gerber or ODB++ files<br/>
These files are output by your EDA tool (Eagle, Altium, etc) and represent the "artwork" for your final design.

If you also want your PCBs to be assembled as well, you're gonna need these:
* Bill of Materials (BOM)<br/>
The Bill of Materials is typically a spreadsheet or CSV file that contains ordering info and quantities for all parts in your design.<br/>
**When ordering please use the following headers**<br/>
  * MFR (required) to specify the manufacturer
  * MFR_PN (required) to specify the manufacturer's part number of the component
  * Digikey (optional) to specify a Digikey part number
* Pick-and-place file<br/>