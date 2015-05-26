This is just a quick experiment.

* Create a folder `SignalsToCollective2` on your hard disk `C:`

* Download [Microsoft's MSXSL tool](http://www.microsoft.com/en-us/download/confirmation.aspx?id=21714) to the same directory.

* Install [CURL for Windows](http://www.confusedbycode.com/curl).
 
* Download all files from the `CommandLine` folder of this repository to the `SignalsToCollective2` folder.

* Modify 3 elements in `signals_to_c2.xml`:

1. Enter your C2DS password
2. Enter your Collective2 trading system ID
3. If CURL is not on the system path, enter the path in this line: `<curlpath>CURL.EXE</curlpath>`

* Run `transform.bat`. This transformation creates `signals_to_c2_curl.bat`. Review this new file if it looks fine.

Lines should look like this one:

`CURL.EXE "https://www.collective2.com/cgi-perl/signal.mpl?cmd=signal&systemid=11111111&pw=YOUR_C2DS_PASSWORD&symbol=ABAX&action=BTO&quant=30&instrument=stock" -o c2_response_ABAX_BTO_6.txt`

If it looks good, you can run the `signals_to_c2_curl.bat` command file. 
It sends signals to Collective2 and stores Collective2 responses to files like `c2_response_ABAX_BTO_6.txt`.

* The `run.bat` does both steps (transform and run) and collects all responses to the `c2_responses.txt` file.


Happy trading!


