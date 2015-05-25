# Overview

If you want to create several recurring signals from one signal specification, you can try this solution.

You can specify start date, trades entry times, trades exit times and a number of days the signals should be generated for.

This solution prepares a set of "parked-until" signals which can be sent to Collective2 then.


# Setup

* Create a folder `SignalsToCollective2` on your hard disk C:
* We need two files from the "Recurring" folder of this repository: `signals_to_c2_recurring.xml` and ` signals_to_c2_recurring.xsl`.

You can download all files from this repository using the "Download ZIP" button from the [main page](https://github.com/Svancara/C2SignalSender) and extract those files to the `C:\SignalsToCollective2` folder or you can right-click following links and use "Save link as...":

Link #1: [signals_to_c2_recurring.xml](https://github.com/Svancara/C2SignalSender/raw/master/Recurring/signals_to_c2_recurring.xml)

Link #2: [signals_to_c2_recurring.xsl](https://github.com/Svancara/C2SignalSender/raw/master/Recurring/signals_to_c2_recurring.xsl)

(Save both files to the `C:\SignalsToCollective2` folder. Make sure that saved files have XML and XSL extensions.)

* Start your Internet Explorer or Firefox and enter the following text to the address bar:

`file://C:/SignalsToCollective2/signals_to_c2_recurring.xml`

* You should see this page:

![signal_sender_example](https://github.com/Svancara/C2SignalSender/raw/master/Recurring/Pictures/signal_sender_example.png)

* Try to click on signals links. You should see this:

![signal_sender_example2](https://github.com/Svancara/C2SignalSender/raw/master/Recurring/Pictures/signal_sender_example2.png)

OK. It works as expected.

# Usage

Your signals data are in the `signals_to_c2_recurring.xml` file. You need to edit it using a "plain text" editor like Notepad, PsPad, Sublime and similar. **WordPad or Word can't be used!**

Open the `signals_to_c2_recurring.xml` file in Notepad. 
The easiest way is to right click the file and use Open with -> Notepad:

![Open with notepad](https://github.com/Svancara/C2SignalSender/raw/master/Recurring/Pictures/open_xml_with_notepad.png)

You can also start Notepad at first and open the file from it. Just be aware that Notepad does not show XML files by default. You need to select "All files" in the Open dialog:

![Open from Notepad](https://github.com/Svancara/C2SignalSender/raw/master/Recurring/Pictures/open_xml_with_notepad2.png)

You will see this:

![Xml in Notepad](https://github.com/Svancara/C2SignalSender/raw/master/Recurring/Pictures/xml_in_notepad.png)

or this (in PsPad):

![Xml in PsPad](https://github.com/Svancara/C2SignalSender/raw/master/Recurring/Pictures/xml_in_pspad.png)

or this (in Sublime):

![Xml in Sublime](https://github.com/Svancara/C2SignalSender/raw/master/Recurring/Pictures/xml_in_sublime.png)

Great!

You need to finish a setup now: 
* enter your Collective2 trading system ID instead of `11111111` in this line: `<systemid>11111111</systemid>`

([How Do I Find My System ID?](https://collective2.zendesk.com/hc/en-us/articles/203159220-How-do-I-find-my-system-ID-))

* enter your Collective2 Data Services Password instead of `YOUR_C2DS_PASSWORD` in this line:
`<password>YOUR_C2DS_PASSWORD</password>`

([What Is The C2 Data Services (C2DS) Password?](https://collective2.zendesk.com/hc/en-us/articles/203005734-What-is-the-C2-Data-Services-C2DS-password-))

For example, if your trading system ID is `123456789` and your C2DS pasword is `grhx_1234`, the desired result is:

`<systemid>123456789</systemid>`

`<password>grhx_1234</password>`

OK. 

You can enter your trading signals now. 

Each signal is on its own line which starts by `<signal` and ends with `/>` 

Change date and times for "parked-until" information in lines:
* `<startDate>2015-06-01</startDate>`
* `<entryTime>15:30:00</entryTime>`
* `<exitTime>21:45:00</exitTime>`

and determine a number of days for which signals will be generated in the line:
`<repeat>3</repeat>`




See current lines as examples.

Save the file and enter `file://C:/SignalsToCollective2/signals_to_c2_recurring.xml` in your browser address bar.

You will see a page with your signals. You can send signals to your Collective2 trading system from it. Just click on links. 

You will see something like this (errors are intentional): 

![signals sent](https://github.com/Svancara/C2SignalSender/raw/master/Simplest/Pictures/signals_to_c2_ie_01.png)


Happy trading!
