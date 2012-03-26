The following behaviours may be set for any element.

;ToDo :
:functions enter, leave, wheelup, wheeldown
:exceptions

<pre>element.update = function(this, dt)</pre>
:Calls <code>element:update(dt)</code> every update, or as specified by <code>element.updateinterval</code>
::<code>dt</code> is passed along by the call to <code>Gspot:update(dt)</code>

<pre>element.updateinterval = seconds</pre>
:Sets an interval at which to call <code>element:update(dt)</code>

<pre>element.click = function(this)</pre>
:Called when the element is clicked with the left mouse button.

<pre>element.rclick = function(this)</pre>
:As above, but applies to the right mouse button.

<pre>element.drag = true</pre>
:Allows this element to be dragged with the mouse, and calls element:drop(bucket) when released.
:Gspot.drag will be a reference to the element while it is being dragged.

<pre>element.rdrag = true(this)</pre>
:As above, but applies to the right mouse button.

<pre>element.drag = function(this)</pre>
:As above, and will be called every update until released.
::<code>this</code> is this element.

<pre>element.rdrag = function(this)</pre>
:As above, but applies to the right mouse button.

<pre>element.drop = function(this, bucket)</pre>
:If set, will be called when this element is dropped.
::<code>this</code> is this element.
::<code>bucket</code> is the topmost element under this element, or false.

<pre>element.rdrop = function(this, bucket)</pre>
:As above, but applies to the right mouse button.

<pre>element.catch = function(this, ball)</pre>
:If set, will be called when an element is dropped onto this element.
::<code>this</code> is this element.
::<code>ball</code> is the element being dropped.

<pre>element.rcatch = function(this, ball)</pre>
:As above, but applies to the right mouse button.

<pre>element.keypress = function(this, key, code)</pre>
:If set, will be called when a key is pressed while this element has focus. Use <code>Gspot:setfocus(this)</code><code>Gspot:unfocus()</code> to set and clear focus, and <code>Gspot.focus</code> to get the element which has focus, or false.
::<code>key, code</code> passed along by the call to <code>Gspot:keypress(key, code)</code>