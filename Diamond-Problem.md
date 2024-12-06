> An ambiguity that arises when two classes B and C inherit from A, and class D inherits from both B and C. If there is a method in A that B and C have overridden, and D does not override it, then which version of the method does D inherit: that of B, or that of C?
>
> ![Diamond Problem Visual](https://upload.wikimedia.org/wikipedia/commons/8/8e/Diamond_inheritance.svg)
>
> ![](https://cppcodingexperiance.wordpress.com/wp-content/uploads/2015/07/5aa33-diamond.jpg)