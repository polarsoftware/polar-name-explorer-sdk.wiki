Welcome to the [Polar Name Extractor](http://name.polarsoftware.com/index.html) Community wiki!

### Polar Name Extractor - .NET Core Component - Coming Soon!

If you have any questions feel free to contact us: support@polarsoftware.com, or find anything you want to know here: [issues](https://github.com/polarsoftware/PolarNameExtractorCommunity/issues).

### Example
```C#
using Polar.PersonNameExtractor;

NameExtractor nameExtractor = new NameExtractor();
var names = nameExtractor.ExtractNames("My name is Rebecca Armstrong, I'm from London.");
var name = names.FirstOrDefault();

Console.WriteLine(name.PersonNameData.FullName);//"Rebecca Armstrong"
Console.WriteLine(name.PersonNameData.First);//"Rebecca"
Console.WriteLine(name.PersonNameData.Last);//"Armstrong"
```

### Licensing in brief
100% royalty free distribution, for desktop and server.




