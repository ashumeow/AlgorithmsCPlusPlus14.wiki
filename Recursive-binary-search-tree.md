**Recursive Binary Search**
<br><br>
1. Binary search for Traversal
<br><br>
-- Inorder<br>
// Algorithm<br>
<code>in_order_traversal(n->left);</code><br>
<code>visit(n);</code><br>
<code>in_order traversal(n->right);</code><br>
<br>
-- PreOrder<br>
// Algorithm<br>
<code>visit(n);</code><br>
<code>pre_order_traversal(n->left);</code><br>
<code>pre_order_traversal(n->right);</code><br>
<br>
-- PostOrder<br>
// Algorithm<br>
<code>post_order_traversal(n->left);</code><br>
<code>post_order_traversal(n->right);</code><br>
<code>visit(n);</code><br>
<br>