# Setup

* Create a folder `SignalsToCollective2` on your hard disk C:
* We need two files from the "Simplest" folder of this repository: `signals_to_c2.xml` and `signals_to_c2.xsl`.

You can download all files from this repository using the "Download ZIP" button and extract those files to the `C:\SignalsToCollective2` folder or you can right-click folowing links and use "Save link as..." (save them to the `C:\SignalsToCollective2` folder):

Link #1: [signals_to_c2.xml](https://github.com/Svancara/C2SignalSender/raw/master/Simplest/signals_to_c2.xml)

Link #2: [signals_to_c2.xsl](https://github.com/Svancara/C2SignalSender/raw/master/Simplest/signals_to_c2.xsl)

* Start your Internet Explorer or Firefox and enter to the address bar:

`file://C:/SignalsToCollective2/signals_to_c2.xml`

* You should see this page:

![signal_sender_example](https://github.com/Svancara/C2SignalSender/raw/master/Simplest/Pictures/signal_sender_example.png)

* Try to click on signals links. You should see this:
![signal_sender_example2](https://github.com/Svancara/C2SignalSender/raw/master/Simplest/Pictures/signal_sender_example2.png)

OK. It works as expected.

# Usage

Your signals data are in the `signals_to_c2.xml` file. You need to edit it using a "plain text" editor like Notepad, PsPad, Sublime and similar. **WordPad or Word can't be used!**

Open it in the Notepad. The easiest is to right click on the file and use Open with -> Notepad:

![Open with notepad](https://github.com/Svancara/C2SignalSender/raw/master/Simplest/Pictures/open_xml_with_notepad.png)

You can also start Notepad at first and open the file from it. Just be aware that Notepad does not show you XML files. You need to select "All files" in the Open dialog:

![Open from Notepad](https://github.com/Svancara/C2SignalSender/raw/master/Simplest/Pictures/open_xml_with_notepad2.png)

You will see this:

![Xml in Notepad](https://github.com/Svancara/C2SignalSender/raw/master/Simplest/Pictures/xml_in_notepad.png)

or this (in PsPad):

![Xml in PsPad](https://github.com/Svancara/C2SignalSender/raw/master/Simplest/Pictures/xml_in_pspad.png)

or this (in Sublime):

![Xml in Sublime](https://github.com/Svancara/C2SignalSender/raw/master/Simplest/Pictures/xml_in_sublime.png)

Great!

You need to finish a setup now: 
* enter your Collective2 trading system ID instead of `11111111` in this line: `<systemid>11111111</systemid>`

([How Do I Find My System ID?](https://collective2.zendesk.com/hc/en-us/articles/203159220-How-do-I-find-my-system-ID-))

* enter your Collective2 Data Services Password instead of `YOUR_C2DS_PASSWORD` in this line:
`<password>YOUR_C2DS_PASSWORD</password>`

([What Is The C2 Data Services (C2DS) Password?](https://collective2.zendesk.com/hc/en-us/articles/203005734-What-is-the-C2-Data-Services-C2DS-password-))

Example:
`<systemid>987654321</systemid>`
`<password>My_secret_password_123</password>`

OK. 

You can enter your trading signals. Each signal has its own line which starts by `<signal' and ends with '/>' 

See current lines as examples.

Save the XML file and enter `file://C:/SignalsToCollective2/signals_to_c2.xml` in your browser address bar.

You will see a page with your signals. You can send signals to your Collective2 trading system from it. Just click on links. 

Happy trading!



