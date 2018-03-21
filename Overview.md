<pre><h2>PD v1.3.9</h2></pre>
![pd.gif](https://github.com/dnaspider/pd/raw/master/pd.gif)
<pre>Keyboard assist
<br/>(PD > input)
Input: A-Z, 0-9, Insert, Right Ctrl
<h3>Basic examples:  (modes)</h3>
* Save code below then press <strong>Right Ctrl</strong> (RCtrl), <strong>release</strong>, then type <strong>test</strong> for output `Hi!`
  (After pressing RCtrl, title bar will show « then type test)

    <strong>«test-»Hi!</strong>

* Type `welc` somewhere to output `ome` 
  (SettingCodeLength: 4)

    <strong>welcome«:{left 2}+{left 2}»</strong>
    
  - RCtrl, W
    <strong>«w»elcome«left*2»«shift»«left*2»«-shift»</strong>
  
  - With white space
    <strong>«w»elcome‹
        «left*2»
        «shift»
            «left*2»
        «-shift»
    ›</strong>

* Press RCtrl then type `t1` to 
  output `Goodbye`

    <strong>«t1»Goodbye</strong>

* Connect

    <strong>«t2»«t1»«ctrl»a«-ctrl»«'print goodbye and select all»</strong>

* Administrator

    pd.exe Properties > Compatibility >
    Run this program as an administrator
<h3>Interface commands:</h3>
    Escape: Stop
    H + Escape: Toggle visibility
    X + Escape: Get «xy:» (clipboard)
    Double click: Toggle (if SettingBackgroundImage has value)
    Ctrl + Double click: Center
    Scroll Lock: Test or repeat 
    
    ⚠ Scroll lock caution: 
    Hold Escape & press Scroll Lock
    again to unlock loop ex. «v-»🗽

<h3>List box commands:</h3>
    Delete: Remove item
    Ctrl + E: Edit
    Ctrl + X: Cut selected item to clipboard  (> v1.3.9)
    Ctrl + C: Copy
    Ctrl + V: Add clipboard

<h3>Text box commands:</h3>
    Ctrl + S: Save
    Ctrl + E: Edit
    Ctrl + U: Update
    Ctrl + F: Find
    Ctrl + Z: Undo
    Ctrl + Y: Redo
    Ctrl + Tab: List focus
    Double click or Tab: Print «»
    Double click empty text box: Print PD > input
    F4: Clear
    F5: Test selected text or full text
    Toggle on/off: ' (Single quote, Backspace)

<h3>Splitter command:</h3>
    Right click: Toggle select

<h3>«» Code list (output)</h3>
    «'comments»	
    «time»	Copy current time to clipboard
    «Time»	Print current time
    «time:»	Replace : with value ex. «time:\»
    «date»	Copy current date to clipboard
    «Date»	Print current date
    «date:»	Replace forward slashes with value 
                ex. «date:-»
    «:»		Sendkeys. Example: «:test+{left 4}»
    «&lt;&lt;»	Print open code bracket 
                (SettingBracketOpen)
    «&gt;&gt;»	Print close bracket
    «iw»«-iw»	Ignore white space («iw + Tab»)
    «ws + Tab»  Ignore white space
    «cb:»	Copy clipboard value. ex. «cb:test»
    «sleep:»	Pause program x ms, Esc to stop
		ex. «sleep:1000» (sleep 1 second)
    «Sleep:»	Pause program x milliseconds
    «,»		Sleep 77ms or «,:» ex. «,:1777»
    «minute:»	Pause program x minutes, Esc to stop
    «to:»	Timeout ex. «to:1000» Timeout 1
                second, press Escape to stop
    «app:»	App activate. ex. «app:PD» 
                (15 second offset) Escape to stop
    «App:»	App activate
    «win»«-win»	Auto complete: «w + Tab»
    «wr + Tab»  Run template ex. «win»r«-win»«app:run»cmd«enter»
    «se + Tab»  Open AppData (exe settings)
    «shift»«-shift» (press shift, release 
                ex. «shift»«up»«-shift»)
    «alt»«-alt»
    «ctrl»«-ctrl»
    «up»
    «right»
    «down»
    «left»
    «tab»
    «space»
    «enter»
    «menu»
    «bs» or «backspace»
    «esc» or «escape»
    «home»
    «end»
    «pu»	page up
    «pd»	page down
    «insert»
    «delete»
    «f1»	F1-F12 ex. «f4»
    «n0»	Number Pad 0-9 ex. «n3»
    «pause» or «break»
    «ps» or «printscreen»
    «nl»	Number lock
    «sl»	Scroll lock
    «MediaStop»
    «MediaPlayPause»
    «MediaNextTrack»
    «MediaPreviousTrack»
    «SelectMedia»
    «vu»	volume up
    «vd»	volume down
    «vm»	volume mute
    «lb»	Left button
    «rb»	Right button
    «mb»	Middle button
    «lc»	Left click
    «lh»	Left hold
    «lr»	Left release
    «mc»	Middle click
    «mh»	Middle hold
    «mr»	Middle release
    «rc»	Right click
    «rh»	Right hold
    «rr»	Right release
    «rp»	Return pointer or «rm»
    «xy»	Get pointer x y	( «xy + Tab» )
                ex. «xy:0-0»
    «x:»	Move pointer x  ex. «x:100» 
                (right 100px)
    «y:»	Move pointer y  ex. «y:-100»
    «audio:»	Play .wav file ex. 
                «audio:C:\Users\..\sound.wav»
    «Audio:»	Play .wav and wait to complete
    «stop-audio»
    «yesno:»	Verify ex. «yesno:Continue?»
    «replace:that|this»	(edit clipboard value)
<h3>Master Settings:</h3>
C:\Users\..\AppData\Local\pd\..\..\user.config
Edit user.config to customize
Delete pd folder to reset
<h3>User.config</h3>
Adjust this value below if using mode two from above
`welc` and would like more input values like `welco` (5)
    SettingCodeLength
    3

(Right Ctrl key: « )
    SettingSpecialKey
    163

(PD > )
    SettingTitleTip
    True

(PD > «good )
    SettingBracketModeOnlyScan
    False

(PD > good )
    SettingSendkeysOnlyMode
    False

(Frequency)
    SettingInterval
    150

    SettingInfiniteLoop
    False

(Interface)
    SettingDarkMode
    True

    SettingDarkModeText
    Lime

    SettingTopMost
    False

    SettingWordWrap
    True

(1 for no opacity)
    SettingOpacity
    0.9

(Auto saved values when closed)
    SettingHeight
    268

    SettingWidth
    300

    SettingLocationTop
    118

    SettingLocationLeft
    78

    SettingTextBox
    Text

    SettingListboxSelectedIndex
    -1

    SettingTabIndex
    0

    SettingSelectionStart
    0

    SettingSelectionLength
    0

    SettingTextBoxZoomFactor
    1

    SettingListBoxFontSize
    8.25

    SettingSplitterDistance
    95

    SettingSplitterWidth
    15

Customize 
    SettingBracketOpen
    «

    SettingBracketClose
    »

    SettingIgnoreWhiteSpaceOpen
    ‹

    SettingIgnoreWhiteSpaceClose
    ›

    SettingInsertSymbol
    į

    SettingBackgroundImage
    &lt;value&gt;C:\Users\..\..\.jpg&lt;/value&gt;

    SettingIcon
    &lt;value&gt;C:\Users\..\..\.ico&lt;/value&gt;

    SettingTitleText
    &lt;value&gt;PD&lt;/value&gt;

</pre>
[Top](https://github.com/dnaspider/PD/wiki/Overview)