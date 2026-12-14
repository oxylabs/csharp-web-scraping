# Web Scraping With C#

[![Oxylabs promo code](https://raw.githubusercontent.com/oxylabs/product-integrations/refs/heads/master/Affiliate-Universal-1090x275.png)](https://oxylabs.io/pages/gitoxy?utm_source=github&utm_medium=referral&utm_content=csharp-web-scraping&utm_campaign=banner&groupid=877)

<p align="left">
  <a href="https://oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=csharp-web-scraping&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/%F0%9F%9A%80_Get_Started-FF6B35?style=for-the-badge" alt="Get started"></a>
  <a href="https://developers.oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=csharp-web-scraping&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/%F0%9F%93%9A_Documentation-4A90E2?style=for-the-badge" alt="Documentation"></a>
  <a href="https://dashboard.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=csharp-web-scraping&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/%F0%9F%93%8A_Dashboard-2EA44F?style=for-the-badge" alt="Dashboard"></a>
  <a href="https://discord.gg/Pds3gBmKMH"><img src="https://img.shields.io/badge/%F0%9F%92%AC_Discord-5865F2?style=for-the-badge" alt="Discord"></a>
  <a href="https://www.youtube.com/@oxylabs"><img src="https://img.shields.io/badge/%E2%96%B6%EF%B8%8F_YouTube-FF0000?style=for-the-badge" alt="YouTube"></a>
</p>

See the full article on our [website](https://oxylabs.io/blog/csharp-web-scraping?utm_source=github&utm_medium=referral&utm_content=csharp-web-scraping&groupid=877), where we also go over how to scrape dynamic pages in C#.

- [What is web scraping with C#?](#what-is-web-scraping-with-c)
- [Practical use cases](#practical-use-cases)
- [Why choose Oxylabs?](#why-choose-oxylabs)
- [FAQ](#faq)
- [Learn more](#learn-more)
- [Contacts](#contacts)

## What is web scraping with C#?

Web scraping with C# means fetching public web pages from a .NET program and turning their HTML
into objects — the same job done elsewhere in Python or Node.js, kept inside the stack the rest of
your application already uses. For a team on .NET that is worth a lot: one build, one deployment,
one set of types.

The ecosystem is small and settled. HTML Agility Pack is the long-standing parser and supports
XPath; CSS selector support comes from its companion package. Neither runs JavaScript, so for
client-side rendered pages you either drive a browser or have the page rendered for you. This guide
takes the straightforward route end to end: download a listing, follow each link, extract the
fields and write a CSV.

## Setup Development environment

```bash
dotnet --version
```
## Project Structure and Dependencies

```bash
dotnet new console
```

```bash
dotnet add package HtmlAgilityPack
```

```bash
dotnet add package CsvHelper
```

## Download and Parse Web Pages

The first step of any web scraping program is to download the HTML of a web page. This HTML will be a string that you’ll need to convert into an object that can be processed further. The latter part is called parsing. Html Agility Pack can read and parse files from local files, HTML strings, any URL, or even a browser. 

In our case, all we need to do is get HTML from a URL. Instead of using .NET native functions, Html Agility Pack provides a convenient class – HtmlWeb. This class offers a Load function that can take a URL and return an instance of the HtmlDocument class, which is also part of the package we use. With this information, we can write a function that takes a URL and returns an instance of HtmlDocument.
The first step is to import the required library files. Open the `Program.cs` file and import the library files using the following code:

```csharp
using HtmlAgilityPack;
```

Then, open `Program.cs` file and enter this function in the class Program:

```csharp
// Parses the URL and returns HtmlDocument object
static HtmlDocument GetDocument(string url)
{
    HtmlWeb web = new HtmlWeb();
    HtmlDocument doc = web.Load(url);
    return doc;
}
```

With this, the first step of the code is complete. The next step is to parse the document. 

## Parsing the HTML: Getting Book Links

In this part of the code, we’ll be extracting the required information from the web page. At this stage, a document is now an object of type HtmlDocument. This class exposes two functions to select the elements. Both functions accept XPath as input and return HtmlNode or HtmlNodeCollection. Here is the signature of these two functions:

```csharp
public HtmlNodeCollection SelectNodes(string xpath);
```

```csharp
public HtmlNode SelectSingleNode(string xpath);
```

Let’s discuss `SelectNodes` first.

For this example – C# web scraper – we are going to scrape all the book details from this page. First, it needs to be parsed so that all the links to the books can be extracted. To do that, open this page in the browser, right-click any of the book links and click Inspect. This will open the Developer Tools. 

After understanding some time with the markup, your XPath to select should be something like this:

```css
//h3/a
```

This XPath can now be passed to the `SelectNodes` function.

```csharp
HtmlDocument doc = GetDocument(url);
HtmlNodeCollection linkNodes = doc.DocumentNode.SelectNodes("//h3/a");
```

Note that the `SelectNodes` function is being called by the `DocumentNode` attribute of the `HtmlDocument`.

The variable `linkNodes` is a collection. We can write a `foreach` loop over it and get the `href` from each link one by one. There is one tiny problem that we need to take care of – the links on the page are relative. Hence, they need to be converted into an absolute URL before we can scrape these extracted links. 

For converting the relative URLs, we can make use of the `Uri` class. We can use this constructor to get a `Uri` object with an absolute URL.

```csharp
Uri(Uri baseUri, string? relativeUri);
```

Once we have the Uri object, we can simply check the `AbsoluteUri` property to get the complete URL.

We can write all this in a function to keep the code organized.

```csharp
static List<string> GetBookLinks(string url)
    {
        var bookLinks = new List<string>();
        HtmlDocument doc = GetDocument(url);
        HtmlNodeCollection linkNodes = doc.DocumentNode.SelectNodes("//h3/a");
        var baseUri = new Uri(url);
        foreach (var link in linkNodes)
        {
            string href = link.Attributes["href"].Value;
            bookLinks.Add(new Uri(baseUri, href).AbsoluteUri);
        }
        return bookLinks;
    }
```

In this function, we are starting with an empty `List<string>` object. In the `foreach` loop, we are adding all the links to this object and returning it.

Now, it’s time to modify the `Main()` function so that we can test the C# code that we have written so far. Modify the function so that it looks like this:

```csharp
static void Main(string[] args)
{
    var bookLinks = GetBookLinks("http://books.toscrape.com/catalogue/category/books/mystery_3/index.html");
    Console.WriteLine("Found {0} links", bookLinks.Count);
}
```

To run this code, open the terminal and navigate to the directory which contains this file, and type in the following:

```bash
dotnet run
```

The output should be as follows:

```
Found 20 links
```

Let’s move to the next part where we will be processing all the links to get the book data.

## Parsing the HTML: Getting Book Details

At this point, we have a list of strings that contain the URLs of the books. We can simply write a loop that will first get the document using the GetDocument function that we’ve already written. After that, we’ll use the SelectSingleNode function to extract the title and the price of the book.

To keep the data organized, let’s start with a class. This class will represent a book. This class will have two properties – Title and Price. It will look like this:

```csharp
public class Book
{
    public string Title { get; set; }
    public string Price { get; set; }
}
```

Now, open a book page in the browser and create the XPath for the `Title – //h1`. Creating an XPath for the price is a little trickier because the additional books at the bottom have the same class applied.

![](https://images.prismic.io/oxylabs-sm/ZTkxNzAzYWUtMzJmZC00YmIwLTg1MTktODgwMTVlYTcyOTg5_pricexpath.png?auto=compress,format&rect=0,0,1623,600&w=1623&h=600&fm=webp&q=75)

The XPath of the price will be this:

```
//div[contains(@class,"product_main")]/p[@class="price_color"]
```

Note that XPath contains double quotes. We will have to escape these characters by prefixing them with a backslash. 

Now we can use the `SelectSingleNode` function to get the Node, and then employ the `InnerText` property to get the text contained in the element. We can organize everything in a function as follows:

```csharp
static List<Book> GetBookDetails(List<string> urls)
{
    var books = new List<Book>();
    foreach (var url in urls)
    {
        HtmlDocument document = GetDocument(url);
        var titleXPath = "//h1";
        var priceXPath = "//div[contains(@class,\"product_main\")]/p[@class=\"price_color\"]";
        var book = new Book();
        book.Title = document.DocumentNode.SelectSingleNode(titleXPath).InnerText;
        book.Price = document.DocumentNode.SelectSingleNode(priceXPath).InnerText;
        books.Add(book);
    }
    return books;
}
```

This function will return a list of `Book` objects. It’s time to update the `Main()` function as well:

```csharp
static void Main(string[] args)
{
    var bookLinks = GetBookLinks("http://books.toscrape.com/catalogue/category/books/mystery_3/index.html");
    Console.WriteLine("Found {0} links", bookLinks.Count);
    var books = GetBookDetails(bookLinks);
}
```

## Exporting Data
If you haven’t yet installed the `CsvHelper`, you can do this by running the command `dotnet add package CsvHelper` from within the terminal.
After installation, import the `CsvHelper` class in your `Program.cs` file like this:
```csharp
using System.Globalization;
using CsvHelper;
```

The export function is pretty straightforward. First, we need to create a `StreamWriter` and send the CSV file name as the parameter. Next, we will use this object to create a `CsvWriter`. Finally, we can use the `WriteRecords` function to write all the books in just one line of code. 

To ensure that all the resources are closed properly, we can use the `using` block. We can also wrap everything in a function as follows:

```csharp
static void exportToCSV(List<Book> books)
{
    using (var writer = new StreamWriter("./books.csv"))
    using (var csv = new CsvWriter(writer, CultureInfo.InvariantCulture))
    {
        csv.WriteRecords(books);
    }
}
```

Finally, we can call this function from the `Main()` function:

```csharp
static void Main(string[] args)
{
    var bookLinks = GetBookLinks("http://books.toscrape.com/catalogue/category/books/mystery_3/index.html");
    var books = GetBookDetails(bookLinks);
    exportToCSV(books);
}
```

Let’s bring together all the snippets and have a look at the complete code:
```csharp
using System.Globalization;
using CsvHelper;
using HtmlAgilityPack;

namespace webscraping
{



    class Program
    {
        static HtmlDocument GetDocument(string url)
        {
            HtmlWeb web = new HtmlWeb();
            HtmlDocument doc = web.Load(url);
            return doc;
        }
        static List<string> GetBookLinks(string url)
        {
            var bookLinks = new List<string>();
            HtmlDocument doc = GetDocument(url);
            HtmlNodeCollection linkNodes = doc.DocumentNode.SelectNodes("//h3/a");
            var baseUri = new Uri(url);
            foreach (var link in linkNodes)
            {
                string href = link.Attributes["href"].Value;
                bookLinks.Add(new Uri(baseUri, href).AbsoluteUri);
            }
            return bookLinks;
        }
        static List<Book> GetBookDetails(List<string> urls)
        {
            var books = new List<Book>();
            foreach (var url in urls)
            {
                HtmlDocument document = GetDocument(url);
                var titleXPath = "//h1";
                var priceXPath = "//div[contains(@class,\"product_main\")]/p[@class=\"price_color\"]";
                var book = new Book();
                book.Title = document.DocumentNode.SelectSingleNode(titleXPath).InnerText;
                book.Price = document.DocumentNode.SelectSingleNode(priceXPath).InnerText;
                books.Add(book);
            }
            return books;
        }
        static void exportToCSV(List<Book> books)
        {
            using (var writer = new StreamWriter("books.csv"))
            using (var csv = new CsvWriter(writer, CultureInfo.InvariantCulture))
            {
                csv.WriteRecords(books);
            }
        }

        static void Main(string[] args)
        {
            var bookLinks = GetBookLinks("http://books.toscrape.com/catalogue/category/books/mystery_3/index.html");
            Console.WriteLine("Found {0} links", bookLinks.Count);
            var books = GetBookDetails(bookLinks);
            exportToCSV(books);
        }


    }
}
```

That’s it! To run this code, open the terminal and run the following command:

```bash
dotnet run
```

Within seconds, you will have a `books.csv` file created.

## Practical use cases

| Use case | What it covers |
| --- | --- |
| Project setup | A .NET console project with the parsing package added |
| Downloading pages | HTML fetched into the program with `HtmlWeb` |
| Parsing | The document queried with XPath and with CSS selectors |
| Following links | Book links collected from a listing page and visited in turn |
| Extracting fields | Title, price and other details read from each product page |
| Exporting | The collected records written out to a CSV file |

## Why choose Oxylabs?

- **Access handled for you:** JavaScript rendering, proxy rotation and traffic challenges are the service's problem, not your code's.
- **Built for scale:** the same infrastructure behind millions of daily requests, with a 195+ country proxy pool underneath.
- **Output you can use:** Markdown, HTML, structured JSON or a screenshot, chosen per request.
- **Pay for results, not attempts:** you are charged for successfully delivered results — see [pricing](https://oxylabs.io/products/web-api/scrape/pricing?utm_source=github&utm_medium=referral&utm_content=csharp-web-scraping&groupid=877).
- **Support around the clock:** 24/7 support, trusted by 15,000+ clients globally.

To evaluate our products before purchasing, you may request a free trial by submitting an inquiry. Free trials are subject to approval and involve no upfront commitment.

## FAQ

### Which library should I use for parsing?

HTML Agility Pack for most work — it is mature, tolerant of broken markup and gives you XPath. Add its CSS selector extension if you prefer selectors, or AngleSharp when you want a parser that models the DOM more strictly.

### Does HTML Agility Pack run JavaScript?

No. It parses the HTML it is given, so a page that builds its content in the browser will appear almost empty. Use a browser automation library such as Playwright for .NET, or have [Web API](https://oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=csharp-web-scraping&groupid=877) render the page and return the finished HTML.

### XPath or CSS selectors?

Whichever expresses the query more clearly. XPath is stronger when you need to select on position or on text content; CSS selectors are shorter for ordinary class and id matching. Both are shown above.

### How do I use a proxy from C#?

Set a `WebProxy` with credentials on the `HttpClientHandler`, or on `HtmlWeb`'s underlying request. [Residential Proxies](https://oxylabs.io/products/residential-proxy-pool?utm_source=github&utm_medium=referral&utm_content=csharp-web-scraping&groupid=877) and [Datacenter Proxies](https://oxylabs.io/products/datacenter-proxies?utm_source=github&utm_medium=referral&utm_content=csharp-web-scraping&groupid=877) both authenticate with a username and password.

### How do I keep a C# scraper from breaking on every site change?

Select on stable attributes rather than generated class names, and treat an empty result as an error instead of an empty row. For supported targets, [Web API](https://oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=csharp-web-scraping&groupid=877) returns structured fields, which removes the selectors from your code altogether.

## Learn more

- [Web API](https://oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=csharp-web-scraping&groupid=877) — managed fetching, rendering and parsing, and its [documentation](https://developers.oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=csharp-web-scraping&groupid=877)
- [Web scraping with C#](https://oxylabs.io/blog/csharp-web-scraping?utm_source=github&utm_medium=referral&utm_content=csharp-web-scraping&groupid=877) — the full write-up
- [Residential Proxies](https://oxylabs.io/products/residential-proxy-pool?utm_source=github&utm_medium=referral&utm_content=csharp-web-scraping&groupid=877) and [Datacenter Proxies](https://oxylabs.io/products/datacenter-proxies?utm_source=github&utm_medium=referral&utm_content=csharp-web-scraping&groupid=877)
- [Pricing](https://oxylabs.io/products/web-api/scrape/pricing?utm_source=github&utm_medium=referral&utm_content=csharp-web-scraping&groupid=877)
- [Web scraping tutorials](https://github.com/oxylabs/web-scraping-tutorials) — the full index of Oxylabs tutorial repositories

## Contacts

If you have questions or need support, reach out at [support@oxylabs.io](mailto:support@oxylabs.io), through live chat on the [Oxylabs Dashboard](https://dashboard.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=csharp-web-scraping&groupid=877), or join our [Discord community](https://discord.gg/Pds3gBmKMH). You can also watch on [YouTube](https://www.youtube.com/@oxylabs) and follow Oxylabs on [GitHub](https://github.com/oxylabs). For enterprise inquiries, contact your dedicated account manager.
