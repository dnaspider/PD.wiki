<pre><h2>PD v1.4.0</h2></pre>
![pd.gif](https://github.com/dnaspider/pd/raw/master/pd.gif)
<pre><h3>Description:</h3>
    Virtual keyboard assist; Keyboard program.
<h3>PD > input:</h3>
    A-Z
    0-9
    Insert
    Space
    Tab
    Right Ctrl:    «        (SettingBracketKey)
    Scroll:        Repeat   (SettingRepeatKey)
<h3>Basic examples:  (modes)</h3>
* Bracket mode with auto backspace: Press <strong>Tab</strong> in the text box to auto print <strong>«»</strong>, type <strong>test-</strong>, press <strong>right</strong>, type <strong>Hi!</strong>,
  and press <strong>Ctrl + S</strong> to save to the list box. After the code is saved to the list box, press <strong>Right Ctrl</strong> (RCtrl), <strong>release</strong>,
  then type <strong>test</strong> for output: <strong>Hi!</strong>
  ⚠ After pressing <strong>RCtrl</strong>, title bar text will show <strong>«</strong> symbol. Now type <strong>test</strong> to run the code.
  PD > «test (this is your PD > input). Minus sign means auto backspace text between <strong>«</strong> and <strong>-</strong> characters.

    <strong>«test-»Hi!</strong>


* Non bracket mode: Save code below to the list box then type <strong>welc</strong> somewhere to output <strong>ome</strong> (SettingCodeLength: 4)

    <strong>welcome«:{left 2}+{left 2}»</strong>
    

  - <strong>RCtrl</strong>, <strong>W</strong> (Bracket mode)

    <strong>«w»elcome«left*2»«shift»«left*2»«-shift»</strong>
  

  - With white space

    <strong>«w»elcome‹
        «left*2»
        «shift»
            «left*2»
        «-shift»
    ›</strong>


* Bracket mode: Save code below to the list box. Press <strong>RCtrl</strong> then type <strong>t1</strong> to output <strong>Goodbye</strong>

    <strong>«t1»Goodbye</strong>


* Open Close Bracket mode scan: Save code below to the list box. Press <strong>RCtrl</strong>, type <strong>pd</strong>, 
  then press <strong>RCtrl</strong> quickly to output: <strong>Hello out there in TV land.</strong>
  ⚠ SettingOpenCloseBracketModeScan must be set to True
  ⚠ Not recommended if SettingBracketKey is set to RCtrlKey but will work if press quickly. (Change SettingBracketKey to something other than a Shift or Ctrl key. ex. F4)

    <strong>«pd-»Hello out there in TV land.</strong>


* Connect Mode: Save code below to the list box. Press <strong>RCtrl</strong> then type <strong>t2</strong> for output

    <strong>«t2»«t1»«ctrl»a«-ctrl»«'print goodbye and select all»</strong>


* Administrator mode:

    pd.exe:  Properties > Compatibility > Run this program as an administrator
    pd.appx: Right click > Run as administrator

<h3>Interface commands:</h3>
    Escape:             Stop
    H + Escape:         Toggle visibility
    X + Escape:         Get «xy:» (clipboard)
    Double click:       Toggle (if SettingBackgroundImage has value)
    Ctrl + Dbl click:   Center
    Scroll Lock:        Test selected text, text box text, or repeat 
    
    ⚠ Scroll lock caution: 
    Unlock loop:        Press <strong>Scroll Lock</strong> again or <strong>Escape + Scroll Lock</strong>  (ex. «v-»🗽)
<h3>List box commands:</h3>
    Delete:             Remove item
    Ctrl + E:           Edit
    Ctrl + X:           Cut and copy selected item to clipboard
    Ctrl + C:           Copy
    Ctrl + V:           Add clipboard
<h3>Text box commands:</h3>
    Ctrl + S:           Save
    Ctrl + E:           Edit
    Ctrl + U:           Update
    Ctrl + F:           Find
    Ctrl + Z:           Undo
    Ctrl + Y:           Redo
    Ctrl + Tab:         List focus
    Double click | Tab: Print «»
    Dbl click if empty: Print PD > input
    F4:                 Clear
    F5:                 Test selected text or full text
    Toggle on/off:      ' (Single quote, Backspace)
<h3>Splitter command:</h3>
    Right click:        Toggle select
<h3>«» Code list (output)</h3>
«code» Auto complete:   <strong>Tab</strong>, <strong>C</strong> (First or first and second letter), <strong>Tab</strong>

«'comments»	
«time»	                Copy current time to clipboard
«Time»	                Print current time
«time:»	                Replace : with value ex. «time:\»
«date»	                Copy current date to clipboard
«Date»	                Print current date
«date:»	                Replace forward slashes with value ex. «date:-»
«:»                     <a href="https://msdn.microsoft.com/en-us/library/system.windows.forms.sendkeys" title="Sendkeys list">Sendkeys</a>. Example: «:test+{left 4}»
«&lt;&lt;»	                Print open code bracket (SettingBracketOpen)
«&gt;&gt;»	                Print close bracket
«iw»«-iw»               Ignore white space («iw + Tab»)
«ws + Tab»              Ignore white space
«cb:»	                Copy clipboard value. ex. «cb:test»
«sleep:»                Pause program x ms, Esc to stop ex. «sleep:1000» (sleep 1 second)
«Sleep:»                Pause program x milliseconds
«,»                     Sleep 77ms or «,:» ex. «,:1777»
«minute:»               Pause program x minutes, Esc to stop
«to:»	                Timeout ex. «to:1000» Timeout 1 second, press Escape to stop
«app:»	                App activate. ex. «app:PD» (15 second offset) Escape to stop
«App:»	                App activate
«win»«-win»             Auto complete: «w + Tab»
«wr + Tab»              Run template ex. «win»r«-win»«app:run»cmd«enter»
«se + Tab»              Open AppData (<strong>pd.exe settings</strong>)
«shift»«-shift»         (press shift, release ex. «shift»«up»«-shift» | Auto complete: Tab, S, Tab)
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
«pu»	                page up
«pd»	                page down
«insert»
«delete»
«f1»	                F1-F12 ex. «f4»
«n0»	                Number Pad 0-9 ex. «n3»
«pause» or «break»
«ps» or «printscreen»
«nl»	                Number lock
«sl»	                Scroll lock
«MediaStop»
«MediaPlayPause»
«MediaNextTrack»
«MediaPreviousTrack»
«SelectMedia»
«vu»	                volume up
«vd»	                volume down
«vm»	                volume mute
«lb»	                Left button
«rb»	                Right button
«mb»	                Middle button
«lc»	                Left click
«lh»	                Left hold
«lr»	                Left release
«mc»	                Middle click
«mh»	                Middle hold
«mr»	                Middle release
«rc»	                Right click
«rh»	                Right hold
«rr»	                Right release
«rp»	                Return pointer or «rm»
«xy»	                Get pointer x y	( «xy + Tab» ) ex. «xy:0-0»
«x:»	                Move pointer x  ex. «x:100» (right 100px)
«y:»	                Move pointer y  ex. «y:-100»
«audio:»                Play .wav file ex. «audio:C:\Users\..\sound.wav»
«Audio:»                Play .wav and wait to complete
«stop-audio»
«yesno:»                Verify ex. «yesno:Continue?»
«replace:that|this»     Edit clipboard value
<h3>Master Settings:</h3>
Edit user.config to customize: 
    First exit program, open and edit user.config, save, then reopen program 

pd.exe user.config location:
    C:\Users\..\AppData\Local\pd\..\1.3\user.config

pd.appx user.config location:
    C:\Users\..\AppData\Local\Packages\pd-_..\LocalCache\Local\pd\pd.exe_Url_..\1.3\user.config

Reset:
    Close program, delete pd folder or user.config, then reopen program
<h3>User.config</h3>Customize options (modes):
    <strong>SettingBracketModeOnlyScan
    False  </strong>(If set to False, `PD > input` will scan both bracket mode: `PD > «good` and non bracket mode: `PD > good`.  If set to True, ignore `PD > good` and only scan `PD > «customshortcut`)</strong>

    <strong>SettingCodeLength
    3  </strong>(Adjust this value if using non bracket mode from above `welc` example and would like more input values like `welco` (5) for your shortcut code)<strong>

    SettingOpenCloseBracketModeScan
    False</strong>  (If set to True, press BracketKey (RCtrl), type your shortcut «code-», now press BracketKey to scan/run)<strong>

    SettingSendkeysOnlyMode
    False</strong>  (If set to True, all bracket codes are ignored after the shortcut. True examples: good{bs 4}Legacy mode. Or: «good»{bs 4}Legacy code here only. No brackets, only sendkeys.)

Customize input values: 
    <strong>SettingBracketKey  </strong>(Right Ctrl Key on the keyboard will initiate bracket mode scan: PD > « )<strong>
    RControlKey  </strong>(<a href="https://msdn.microsoft.com/en-us/library/system.windows.forms.keys" title="Key Enumeration">List</a>)<strong>

    SettingRepeatKey
    Scroll </strong>(scroll lock key)<strong>

    SettingInsertSymbol  </strong>(insert key)<strong>
    į</strong>

Interface:
    <strong>SettingTitleText
    &lt;value&gt;PD&lt;/value&gt;

    SettingTitleTip  </strong>(Show input text in programs title bar: `PD > input`)<strong>
    True

    SettingBackgroundImage
    &lt;value&gt;C:\Users\..\..\.jpg&lt;/value&gt;  </strong>(.png, .jpg, .gif, etc.)<strong>

    SettingIcon
    &lt;value&gt;C:\Users\..\..\.ico&lt;/value&gt;

    SettingDarkMode
    True

    SettingClickItemToRun
    False

    SettingDarkModeText
    Lime

    SettingTopMost
    False

    SettingWordWrap
    True

    SettingOpacity
    0.9  </strong>(1 for no opacity)</strong><strong>

    SettingBracketOpen
    «

    SettingBracketClose
    »

    SettingIgnoreWhiteSpaceOpen
    ‹

    SettingIgnoreWhiteSpaceClose
    ›</strong>

Frequency:
    <strong>SettingInterval
    150

    SettingInfiniteLoop
    False</strong>

Auto saved values when closed:
    <strong>SettingHeight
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

    SettingSplitterWidth</strong>  (splitter bar thickness)<strong>
    15</strong>
</pre>
[Top](https://github.com/dnaspider/PD/wiki/Overview)