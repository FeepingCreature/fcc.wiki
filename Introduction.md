Neat is a C-like language. Knowledge of C is recommended. At the least, you need to know these concepts: function, variable, declaration, type, scoping. If you do not know any of these, ask a programmer to explain.

== Basics ==

Neat files have the extension ".nt". Every file is a module. Every file starts with a <i>module statement</i>, "module <modulename>; ". For instance, the file a/b/c.nt is "module a.b.c; ", or "module b.c; ", or "module c; ".

Whitespace and comments are the same as in D, which are mostly the same as in C. /+ +/ are nestable comments.

Modules contain variable declarations, function declarations, alias declarations, type declarations, and imports.

A namespace is anything that contains named things. Each module forms a namespace. You can access named things from other modules by importing the other module. The syntax is "import mod1, mod2, mod3; ".

Names of things may include dashes. In case of ambiguity, the longest match will be used.

Neat knows types. I will use "TYPE" for "any type".

Neat knows statements. Statements are terminated by semicolons.

Neat knows expressions. Expressions are things that have a value and a type.

== Types ==

Neat knows the following basic types (size in bytes in parentheses): void(?), char(1), byte(1), short(2), int(4), long(8), float(4), double(8).

void means "no type".

Neat knows constructed types. Constructed types are created by combining other types.

== Expressions ==

Numbers are expressions. Numbers may contain underscores for clarity. Numbers have the type "int", except if they are of the form "0.5" (double) or "0.5f" (float).

Arithmetic expressions have the form "a+b", "a-b", "a*b", "a/b", "a%b", "a&b", "a|b" or "a xor b" (% is modulo, & is binary and, | is binary or).

Value expressions implicitly convert to all types that can definitely contain them. For instance, 5 is an int but implicitly converts to short and byte.

Any expression of a type implicitly converts to "larger" types. Any short implicitly converts to int. This is called "integer promotion".

Variable names are expressions that evaluate to the value of the variable.

Expressions can be converted to other expressions using a cast. A cast has the form "TYPE: EXPR". Casts try to be smart; array casts will recalculate the length, object casts will check the target type, float-to-int casts will truncate.
However, expressions can _always_ be cast to types of the same size.

Example: "float:4", "float[]: [2, 3, 4]" (though: better is [2f, 3, 4]).

== Statements ==

Neat knows variable declarations. Variable declarations are statements or expressions. Defining a variable has the syntax "TYPE variablename1, variable2 = initializer-expression, variable3"; When the variable is created, it will be initialized with the initializer expression, or otherwise to zero.

The type may be "auto", in which case the type of each variable will be taken from its initializer expression. Example: "auto i = 4; " is equivalent to "int i = 4; ".

== Tuples ==

Neat knows type tuples. A type tuple is an ordered set of types. A type tuple is specified via "(TYPE, TYPE, TYPE)".

Example: "(int, float) a; ". "a" is a variable of type "(int, float)"; that is, consisting of an int and a float.

<b>There is no such thing as a single-entry tuple</b>. Tuples with one type are always the same as that type. <b>(T) is T</b>.

Neat also knows expression tuples, which have the form "(ex1, ex2)". The type of an expression tuple is a tuple of the types of its expressions.

== Pointers ==

Neat knows pointers. A pointer has the form "TYPE*". A pointer contains the address of a value of type TYPE.

For a pointer expression, it can be dereferenced (accessed) by writing "*EXPR"; if EXPR is of type "TYPE*", the type of "*EXPR" is "TYPE".
A reference expression (which has a known position in memory) can be referenced (its address taken) by writing "&EXPR"; if EXPR is of type "TYPE", the type of "&EXPR" is "TYPE*".

"null" is a void pointer, initialized to zero. It implicitly converts to any other pointer type. "null" is the "null pointer", and the default initializer for pointers.

== Arrays ==

Neat knows arrays. An array has the form "TYPE[]". An array is equivalent to a tuple of "(int, TYPE*)"; the length of the array and a pointer to the array data.

If EXPR has the type TYPE[], EXPR.ptr is the pointer and EXPR.length is the length. You can access elements of the array by using EXPR[index].
Index may be a tuple; in this case, the result is a tuple of all elements of the original tuple used as separate indices. Example: int[] EXPR=[2, 3], EXPR[(1, 0)] is (3, 2).

Arrays define the "concatenation operator", '~'. Two arrays, when concatenated, allocate a new array consisting of the two original arrays.

TYPE[~] is an <i>Extended Array</i>. Extended arrays are equivalent to a tuple of "(int, int, TYPE*)"; the capacity, the length and a pointer.

The capacity is the amount of usable memory that the pointer points to. Concatenating an extended array with an array will not reallocate if the result fits in the usable memory of the first array.

TYPE[auto~] is a <i>Managed Array</i>. Managed arrays are extended arrays that have ownership of the memory they point to. When reallocating due to a concatenation, the old memory will be freed.
In other languages, this is known as an "appender" or "array builder".

If "index" is omitted, the expression is called the "full slice" (EXPR[]). This can be used to quickly convert a managed array to a regular array.

[ex, ex, ex] is an array literal. All expressions must be convertible to the type of the first expression. The type is (type-of ex)[].

== Strings ==

"text" is a string. string is defined as an alias of "char[]".

"something something" may also be a <i>Format String</i>. This is the case if it contains things like "$varname" or "$(expression)". Format strings are implicitly converted to a concatenation; for instance, "$a $b" is equivalent to ""~__format_expr(a)~" "~__format_expr(b). Note that __format_expr is not its real name - the compiler has built-in formatting capabilities for most types. Just use "$(expr)" to access them.

== Ranges and Slices ==

Neat knows ranges. A range is an expression that has the form "EX1 .. EX2"; read "from EX1 to EX2". The range represents an ordered range of values from EX1 to EX2 in steps of 1. The range is start-inclusive, end-exclusive.

Example: 2..5 represents 2, 3, 4.

Using a range as an array index returns a sub-array over the indices represented by the range. It is called a slice; the operation is called slicing.

Example: "hello world"[6..11] == "world".

In the context of an array index, "$" is a shortcut for "array.length".

Example: "hello world"[6..$] == "world".

== Functions ==

Modules contain functions. Functions have return values and parameters. Parameters have a type and a name. Parameters must be provided (in order) when calling a function.

If a function is to not return a value, use the return type "void".

Function declarations have the form "RETURNTYPE name(PARAMTYPE paramname, PARAMTYPE param2) FUNCTION_STATEMENT".

Parameters may take initializers; parameters with initializers may be omitted when the function is called.

Example: "int add(int a, b = 5) { return a + b; }" may be called as "add 2" or "add (2, 3)" or "add (2, b => 7)". The last form is called a "named parameter".

The function return type may be given as "auto"; in that case, it will be taken from the type of the first return statement.

One module must contain a function called "main"; this module is the main module. The main function must have the return types "void" or "int", and may take a parameter of "string[] args".

== Statements Again ==

Scopes are statements. A scope is a "{", followed by a list of statements, followed by "}". A scope is a namespace. Executing a scope means executing all its statements, in order. Scopes must not be terminated by semicolons.

Assignments are statements. An assignment has the form "a = b; ".

Assignments can be combined with an arithmetic operator: the form "a ?= b; " is equivalent to "a = a ? b; ".

== LValue Expressions ==

Expressions may be "lvalue expressions". An lvalue expression (or lvalue) is an expression that can be assigned to. It is called an lvalue because it is a value that may stand on the <b>l</b>eft side of an assignment.
Non-lvalue expressions are thus "rvalues".

A tuple of lvalues is called a reference tuple. Reference tuples may be assigned to.

Variable declarations may be expressions; in that case, declaring multiple variables requires the syntax "TYPE (name1, name2, name3)". The value of this expression is a reference tuple of the declared variables.

Example: "int (a, b) = (2, 3); ".

== Function Calls ==

A function followed by an expression that matches its parameters is a function call expression. Evaluating it calls the function with the argument and produces its return value.

Example: "assert (add (2, 3) == 5)". Note that this is equivalent to "auto tup = (2, 3); assert (add tup == 5)".

Every expression implicitly converts to a namespace containing all possible partial applications of that expression to matching functions.
You are not required to understand that sentence; just know that any function call of "fun (a, b)" can also be written as "a.fun(b)".

If a function does not take parameters, the empty tuple may sometimes be omitted. "foo();" is the same as "foo;".

== Statements, Once More ==

A return statement has the form "return EXPRESSION; ". It returns EXPRESSION from the current function. If the return type is "void", the EXPRESSION must be omitted.

An expression statement has the form "EXPRESSION; ". This evaluates the expression and discards the resulting value.

"If" statements have the form "if CONDITIONAL STATEMENT1 [else STATEMENT2]". I trust this is obvious.

Alias statements can be used to give an expression or type a new name, by which it can then be accessed. Example: "alias five = 5, six = 6, sum = five + six; ". Aliases can be "type aliases" or "expression aliases", for types and expressions respectively. As opposed to variables, expression aliases are evaluated every time they are used!

The While statement has the form "while conditional statement". While conditional holds, the statement is executed.

The C for loop statement is supported. "for" can also be used as an alias for "while".

== Conditionals ==

Neat knows conditionals. A conditional is a testable thing, which can be either true or false when tested. Conditionals may implicitly convert to bool; otherwise, use the "eval" keyword. Conditionals include "a == b", "a <= b", "a > b", "a" (equivalent to "a != null" or "a != 0").

== Iterators ==

Neat knows iterators.

Iterators are things that define two operations: "take value" and "advance". "advance" changes the current value of the iterator.

Iterators are conditionals. They advance when tested, producing true if they could advance to a new value.

"LVALUE <- ITERATOR" is an "evaluation". It is a conditional that produces true if the iterator could advance, <i>and assigns the new value to LVALUE</i>.

Ranges and arrays implicitly convert to iterators over their values.

Example:

int s;
for int i <- 0..10 { s += i; }

"i" will take the values 0 to 9 for each pass of the loop.

Note that the ITERATOR expression is saved outside the loop; the above syntax is equivalent to "auto range = 0..10; for int i <- range { s += i; }".

Most iterators do not have a declarable type. The use of "auto" is thus required. Note that using an iterator simultaneously in two places is an undefined operation - iterators cannot be copied!

There are some built-in iterators but I think they're really beyond the scope of this document. Go ask feep (advanced classes!).

== Function pointers ==

A function pointer is an expression containing the address of a function. Function pointers can be called like regular functions. A function pointer type has the form "RETURN_TYPE function(PARAMETERS)" and is syntactically comparable to a function declaration.

Example: int add(int a, b) { return a+b; } int function(int, int) addfun = &add;

== Delegates ==

Functions may be nested in other functions, and access the surrounding function's variables via a hidden context pointer. The address of such a function cannot be reduced to a function pointer, since the context pointer must also be stored. The combination of function pointer and context is called a delegate. A delegate type has the form "RETURN_TYPE delegate(PARAMETERS)", and is equivalent to "(RETURN_TYPE function(PARAMETERS, void*), void*)".

Note that the delegate of a nested function is only valid as long as the surrounding functions exist! You cannot escape, via return or global variables, references to a nested function beyond the lifetime of its context.
