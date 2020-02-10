# How to deserialize an object: 

You can deserialize a .Json file with the .Deserialize (). Or if the object's constructor is empty can use JsonManager.Deserialize<>()

### Using Deserialize

```
var dog = new Dog();
dog = dog.Deserialize();
```
This method returns the object without modifications if .Json file not exist

### Using JsonManager.Deserialize<>()

```
var dog = JsonManager.Deserialize<Dog>();
```
This method returns an empty object if .Json file not exist

## Reading in other path 

If you saved a file with SerializeIn method, must use DeserializeIn method for read this file, or change DefaultPath property.

For this example:

```
var cat= new Cat()
{
      Name = "Snowball",
      Color = "black",
};

cat.SerializeIn("D:\\");
```

Can deserialize this file using:

```
var cat = JsonManager.DeserializeIn<Cat>("D:\\")
```
Or: 

```
var cat= new Cat();
cat = cat.DeserializeIn("D:\\");
```

## Reading a file with custom name

If you saved a file with custom name, can read that with an overload of Deserialize or DeserializeIn function.

For this example:

```
//Creating a dog
var dog = new Dog()
{
      Name = "Rocky",
      Color = "Brown",
};

dog.Serialize("Dog1");

//Creating a cat
var cat= new Cat()
{
      Name = "Snowball",
      Color = "black",
};

cat.SerializeIn("D:\\", "Cat1");
```
### Reading Dog1 (in default directory):

```
var dog = JsonManager.Deserealize<Dog>("Dog1")
```
Or
```
var dog = new Dog();
dog = dog.Deserealize("Dog1")
```
### Reading Cat1 (in custom directory):
```
var cat = JsonManager.Deserealize<Cat>("D:\\","Cat1")
```
Or
```
var cat = new Cat();
cat = cat.Deserealize("D:\\","Cat1")
```