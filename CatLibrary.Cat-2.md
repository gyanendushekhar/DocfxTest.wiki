   Class Cat<T, K>          

Toggle navigation [![](../logo.svg)](../index) 

[](#sidetoggle)

Class Cat<T, K>
===============

Here's main class of this _Demo_.

You can see mostly type of article within this class and you for more detail, please see the remarks.

this class is a template class. It has two Generic parameter. they are: `T` and `K`.

The extension method of this class can refer to [ICatExtension](CatLibrary.ICatExtension) class

##### Inheritance

System.Object

Cat<T, K>

##### Implements

[ICat](CatLibrary.ICat)

[IAnimal](CatLibrary.IAnimal)

##### Inherited Members

System.Object.Equals(System.Object, System.Object)

System.Object.GetHashCode()

System.Object.GetType()

System.Object.MemberwiseClone()

System.Object.ToString()

System.Object.ReferenceEquals(System.Object, System.Object)

###### **Namespace**: [CatLibrary](CatLibrary)

###### **Assembly**: cs.temp.dll.dll

##### Syntax

    [Serializable]
    public class Cat<T, K> : ICat, IAnimal where T : class, new()
        where K : struct

##### Type Parameters

| Name | Description |
| --- | --- |
| T |This type should be class and can new instance.|
| K |This type is a struct type, class type can't be used for this parameter.|##### **Remarks**

Here's all the content you can see in this class.

##### **Examples**

Here's example of how to create an instance of this class. As T is limited with `class` and K is limited with `struct`.

        var a = new Cat(object, int)();
        int catNumber = new int();
        unsafe
        {
            a.GetFeetLength(catNumber);
        }

As you see, here we bring in **pointer** so we need to add `unsafe` keyword.

### Constructors

#### Cat()

Default constructor.

##### Declaration

    public Cat()

#### Cat(T)

Constructor with one generic parameter.

##### Declaration

    public Cat(T ownType)

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| T | ownType |This parameter type defined by class.|#### Cat(String, out Int32, String, Boolean)

It's a complex constructor. The parameter will have some attributes.

##### Declaration

    public Cat(string nickName, out int age, string realName, bool isHealthy)

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.String | nickName |it's string type.|
| System.Int32 | age |It's an out and ref parameter.|
| System.String | realName |It's an out paramter.|
| System.Boolean | isHealthy |It's an in parameter.|### Fields

#### isHealthy

Field with attribute.

##### Declaration

    [ContextStatic]
    [NonSerialized]
    public bool isHealthy

##### Field Value

| Type | Description |
| --- | --- |
| System.Boolean |  |### Properties

#### Age

Hint cat's age.

##### Declaration

    protected int Age { get; set; }

##### Property Value

| Type | Description |
| --- | --- |
| System.Int32 |  |#### Item\[String\]

This is index property of Cat. You can see that the visibility is different between `get` and `set` method.

##### Declaration

    public int this[string a] { protected get; set; }

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.String | a |Cat's name.|##### Property Value

| Type | Description |
| --- | --- |
| System.Int32 |Cat's number.|#### Name

EII property.

##### Declaration

    public string Name { get; }

##### Property Value

| Type | Description |
| --- | --- |
| System.String |  |### Methods

#### CalculateFood(DateTime)

It's a method with complex return type.

##### Declaration

    public Dictionary<string, List<int>> CalculateFood(DateTime date)

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.DateTime | date |Date time to now.|##### Returns

| Type | Description |
| --- | --- |
| System.Collections.Generic.Dictionary<System.String, System.Collections.Generic.List<System.Int32\>> |It's a relationship map of different kind food.|#### Equals(Object)

Override the method of `Object.Equals(object obj).`

##### Declaration

    public override bool Equals(object obj)

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.Object | obj |Can pass any class type.|##### Returns

| Type | Description |
| --- | --- |
| System.Boolean |The return value tell you whehter the compare operation is successful.|##### Overrides

System.Object.Equals(System.Object)

#### GetTailLength(Int32\*, Object\[\])

It's an `unsafe` method. As you see, `catName` is a **pointer**, so we need to add `unsafe` keyword.

##### Declaration

    public long GetTailLength(int *catName, params object[] parameters)

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.Int32\* | catName |Thie represent for cat name length.|
| System.Object\[\] | parameters |Optional parameters.|##### Returns

| Type | Description |
| --- | --- |
| System.Int64 |Return cat tail's length.|#### Jump(T, K, ref Boolean)

This method have attribute above it.

##### Declaration

    [Conditional("Debug")]
    public void Jump(T ownType, K anotherOwnType, ref bool cheat)

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| T | ownType |Type come from class define.|
| K | anotherOwnType |Type come from class define.|
| System.Boolean | cheat |Hint whether this cat has cheat mode.|##### Exceptions

| Type | Condition |
| --- | --- |
| System.ArgumentException |This is an argument exception|### Events

#### ownEat

Eat event of this cat

##### Declaration

    public event EventHandler ownEat

##### Event Type

| Type | Description |
| --- | --- |
| System.EventHandler |  |### Operators

#### Addition(Cat<T, K>, Int32)

Addition operator of this class.

##### Declaration

    public static int operator +(Cat<T, K> lsr, int rsr)

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| [Cat](CatLibrary.Cat-2)<T, K> | lsr |...|
| System.Int32 | rsr |\~~~|##### Returns

| Type | Description |
| --- | --- |
| System.Int32 |Result with _int_ type.|#### Explicit(Cat<T, K> to Tom)

Expilicit operator of this class.

It means this cat can evolve to change to Tom. Tom and Jerry.

##### Declaration

    public static explicit operator Tom(Cat<T, K> src)

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| [Cat](CatLibrary.Cat-2)<T, K> | src |Instance of this class.|##### Returns

| Type | Description |
| --- | --- |
| [Tom](CatLibrary.Tom) |Advanced class type of cat.|#### Subtraction(Cat<T, K>, Int32)

Similar with operaotr +, refer to that topic.

##### Declaration

    public static int operator -(Cat<T, K> lsr, int rsr)

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| [Cat](CatLibrary.Cat-2)<T, K> | lsr |  |
| System.Int32 | rsr |  |##### Returns

| Type | Description |
| --- | --- |
| System.Int32 |  |### Explicit Interface Implementations

#### IAnimal.Eat()

EII method.

##### Declaration

    void IAnimal.Eat()

#### IAnimal.Eat(String)

Implementation of Eat(food)

##### Declaration

    void IAnimal.Eat(string food)

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.String | food |Food to eat|#### IAnimal.Eat<Tool>(Tool)

EII template method.

##### Declaration

    void IAnimal.Eat<Tool>(Tool a)
        where Tool : class

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| Tool | a |Tool name.|##### Type Parameters

| Name | Description |
| --- | --- |
| Tool |Tool for eat.|#### IAnimal.Item\[Int32\]

EII index.

##### Declaration

    string IAnimal.this[int a] { get; }

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| System.Int32 | a |Cat's number.|##### Returns

| Type | Description |
| --- | --- |
| System.String |Cat's name.|#### ICat.eat

EII event.

##### Declaration

    event EventHandler ICat.eat

##### Returns

| Type | Description |
| --- | --- |
| System.EventHandler |  |### Implements

[ICat](CatLibrary.ICat)

[IAnimal](CatLibrary.IAnimal)

##### In This Article

[Back to top](#top) Generated by **DocFX**