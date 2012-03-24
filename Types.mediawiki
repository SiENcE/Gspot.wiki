The following object types are used within Gspot.

=== element ===
<pre>element = {
  type = string,
  label = string,
  pos = position,
  parent = element or nil,
  children = table,
  display = true,
  orig = position,
  color = table,
}</pre>
element inherits from <code>Gspot[element.type]</code> and <code>Gstop.util</code>. See [[Utility functions]].

=== position ===
<pre>element.pos = {
  x = number,
  y = number,
  w = number,
  h = number,
}
element.pos = element:newpos({number, number, number, number})</pre>

=== values ===
<pre>element.values = {
  min = number,
  max = number,
  current = number,
  step = number
}
element.vaues = element:scrollvalues({number, number, number, number})</pre>