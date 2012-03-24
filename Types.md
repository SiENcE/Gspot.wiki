The following object types are used within Gspot.

<pre>element = {label = string, pos = position, parent = element or nil, children = table, display = true, orig = position, color = table}</pre>
element inherits from Gstop.util. See [[Utility functions]].

<pre>element.position = {x = number, y = number, w = number, h = number}
element.position = element:newpos({number, number, number, number})</pre>

<pre>element.values = {min = number, max = number, current = number, step = number}
element.vaues = element:scrollvalues({number, number, number, number})</pre>