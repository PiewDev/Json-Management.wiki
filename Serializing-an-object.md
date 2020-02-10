# How to serialize an object: 

You can serialize any object calling .Serialize() after him. This .Json file will be saved in the project directory (Directory.GetCurrentDirectory). The name of .Json file will be class name of object.  

```
var dog = new Dog()
{
      Name = "Rocky",
      Color = "Brown",
};

dog.Serialize();

```

This method works with all objects, collections include.

## Saving in other path 

Changing the DefaulthPath property you can change the directory where to save .Json file

```
JsonManager.DefaultPath = "C:\\";
```
Now .Json files be will saved in C disk every time you call object.Serialize(). This Path also affect Deserialize method.

If you want save a single .Json file in other path, can use .SerializeIn function

```
var cat= new Cat()
{
      Name = "Snowball",
      Color = "black",
};

cat.SerializeIn("D:\\");

```
Now Cat.json be saved in disk D, but others objects be serialized in DefaultPath.

## Changing the name of file

For default the name of .Json file is class name of object. This can be change using the overload of .Serialize and .SerializeIn

### Using Serialize

```
var dog = new Dog()
{
      Name = "Rocky",
      Color = "Brown",
};

dog.Serialize("Dog1");
```
### Using SerializeIn

```
var cat= new Cat()
{
      Name = "Snowball",
      Color = "black",
};

cat.SerializeIn("D:\\", "Cat1");

```
