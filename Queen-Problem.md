**N-Queen Problem:-**<br>
<code>Nqueens(i, n) {</code><br>
<code>for x = 1 to n do</code><br>
<code>{</code><br>
<code>if(i, x) then</code><br>
<code>{</code><br>
<code>a[i] = x;</code><br>
<code>if(i = n) then</code><br>
<code>{</code><br>
<code>write(a[1 : n]);</code><br>
<code>else {</code><br>
<code>Nqueens(i + 1, n);</code><br>
<code>} } } }</code><br>
<br>
**8-Queen Problem:-**<br>
<code>8queens(i, 8) {</code><br>
<code>for x = 1 to 8 do</code><br>
<code>{</code><br>
<code>if(i, x) then</code><br>
<code>{</code><br>
<code>a[i] = x;</code><br>
<code>if(i = 8) then</code><br>
<code>{</code><br>
<code>write(a[1 : 8]);</code><br>
<code>else {</code><br>
<code>8queens(i + 1, 8);</code><br>
<code>} } } }</code><br>