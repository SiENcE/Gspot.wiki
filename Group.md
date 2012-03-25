A box with a label, aligned top left.

Examples :

<code>Gspot:group()</code> renders a group of default size with no label

<code>local parentgroup = Gspot:group('Group', {128, 128, 128, 128})</code> renders a group of the given dimensions, with a label

<code>Gspot:group('Group', {x = 128, y = 128}, parentgroup)</code> as above, but using some default values, and positioned relative to parentgroup</pre>