A text input box, which gains focus when clicked, and calls element:done() when it has focus and the enter key is pressed.

<code>local input = Gspot.input(label, pos, parent)

Additional values :
:string <code>value</code> the text
:number <code>cursor</code> the position of the cursor
:number <code>cursorlife</code> used to blink the cursor when the element has focus
:number <code>keydelay</code>
:number <code>keyrepeat</code>

Reserved behaviours : <code>click, keypress, done</code>
----