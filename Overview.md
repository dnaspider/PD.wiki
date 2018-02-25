Welcome to the PD wiki!
<pre>PD 1.2
Keyboard assist
Input: A-Z, 0-9, Insert

H + Escape: Toggle visibility
Scroll lock: Test or repeat

List box commands:
    Delete: Remove item
    Ctrl + E: Edit
    Ctrl + V: Add clipboard

Text box commands:
    Ctrl + S: Save
    Ctrl + E: Edit
    Ctrl + U: Update
    Ctrl + Z: Undo
    Ctrl + Y: Redo
    Double click or Tab: Print «»
    F4: Clear
    F5: Test selected text or full text

Splitter command:
    Right click: Toggle select

Basic examples:  (modes)

* Press RCtrl then type `test` for output `Hi!`
    «test-»Hi!

* Type `welc` somewhere to output `ome` (SettingCodeLength: 4)
    welcome«:{left 2}+{left 2}»

* Press RCtrl then type `t1` for output `Goodbye`
    «t1»Goodbye

* Connect
    «t2»«t1»

«» Code list
    «'comments»	
    «time»	Copy current time to clipboard
    «Time»	Print current time
    «time:»	Replace : with value ex. «time:\»
    «date»	Copy current date to clipboard
    «Date»	Print current date
    «date:»	Replace forward slashes with value ex. «date:-»
    «:»		Sendkeys. Example: «:test+{left 4}»
    «&lt;&lt;»	Print open code bracket (SettingBracketOpen)
    «&gt;&gt;»	Print close bracket
    «iw»	Ignore white space («iw + Tab»)
    «cb:»	Copy clipboard value. ex. «cb:test»
    «sleep:»	Pause program x milliseconds ex. «sleep:1000» (sleep 1 second)
    «,»		Sleep 77ms or «,:1777»
    «to:»	Timeout ex. «to:1000» (timeout 1 second, press Escape to stop)
    «app:»	App activate. ex. «app:PD» (15 second offset)
    «win»«-win»	( «w + Tab» Auto complete )
    «shift»«-shift» (press shift, release ex. «shift»«up»«-shift»)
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
    «audio:»	Play .wav file
    «Audio:»	Play .wav and wait to complete
    «stop-audio»
    «yesno:»	Verify ex. «yesno:Continue?»
    «replace:that|this»	(edit clipboard value)

Master Settings setup: 
    Paste in bottom half of pd.exe.config to user.config to tweak settings
    (pd.exe.config -&gt; user.config)
    C:\Users\..\AppData\Local\pd
    Delete pd folder to reset

User.config
(Adjust this if using mode two from above `welc` and would like more input values like `welco` (5) ) 
SettingCodeLength
3

SettingSpecialKey
163
(Right Ctrl key)

SettingTitleTip
True
(PD > )

SettingBracketModeOnlyScan
False
(Ignore mode # two)

SettingInterval
150
(Frequency)

SettingDarkMode
True

SettingDarkModeText
Lime

SettingOpacity
0.9
(1 for no opacity)

SettingTopMost
False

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

(Values for fixed size option)
    SettingFixedSize
    False

    SettingFixedSizeHeight
    200

    SettingFixedSizeWidth
    253

(v1.0.0)
    SettingSendkeysOnlyMode
    False

Customize 
    SettingBracketOpen
    «

    SettingBracketClose
    »
</pre>
