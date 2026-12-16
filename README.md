# Web Scraping With RegEx

[![Oxylabs promo code](https://raw.githubusercontent.com/oxylabs/product-integrations/refs/heads/master/Affiliate-Universal-1090x275.png)](https://oxylabs.io/pages/gitoxy?utm_source=github&utm_medium=referral&utm_content=regex-web-scraping&utm_campaign=banner&groupid=877)

<p align="left">
  <a href="https://oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=regex-web-scraping&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/%F0%9F%9A%80_Get_Started-FF6B35?style=for-the-badge" alt="Get started"></a>
  <a href="https://developers.oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=regex-web-scraping&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/%F0%9F%93%9A_Documentation-4A90E2?style=for-the-badge" alt="Documentation"></a>
  <a href="https://dashboard.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=regex-web-scraping&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/%F0%9F%93%8A_Dashboard-2EA44F?style=for-the-badge" alt="Dashboard"></a>
  <a href="https://discord.gg/Pds3gBmKMH"><img src="https://img.shields.io/badge/%F0%9F%92%AC_Discord-5865F2?style=for-the-badge" alt="Discord"></a>
  <a href="https://www.youtube.com/@oxylabs"><img src="https://img.shields.io/badge/%E2%96%B6%EF%B8%8F_YouTube-FF0000?style=for-the-badge" alt="YouTube"></a>
</p>

- [What is RegEx web scraping?](#what-is-regex-web-scraping)
- [Creating a virtual environment](#creating-a-virtual-environment)
- [Installing requirements](#installing-requirements)
- [Importing the required libraries](#importing-the-required-libraries)
- [Sending the GET request](#sending-the-get-request)
- [Selecting data](#selecting-data)
- [Processing the data using RegEx](#processing-the-data-using-regex)
- [Saving the output](#saving-the-output)
- [Practical use cases](#practical-use-cases)
- [Why choose Oxylabs?](#why-choose-oxylabs)
- [FAQ](#faq)
- [Learn more](#learn-more)
- [Contacts](#contacts)

## What is RegEx web scraping?

RegEx web scraping means pulling values out of a page with regular expressions — pattern matching
over the raw HTML as text — instead of walking a parsed document tree. A pattern describes the
characters around the value you want, and `re.findall` returns every piece of text that matches.

It is a sharp tool with a narrow handle. For a value with a stable, local shape — a price, a date,
an ID inside an attribute — a regular expression is short and fast. For anything that depends on
the structure of the document, a parser is the right answer, which is why this tutorial uses
BeautifulSoup to isolate a region first and applies regular expressions only inside it.

## Creating a virtual environment

```bash
python3 -m venv scrapingdemo
```

```bash
source ./scrapingdemo/bin/activate
```

## Installing requirements

```bash
pip install requests
```

```bash
pip install beautifulsoup4
```

## Importing the required libraries

```python
import requests
from bs4 import BeautifulSoup 
import re
```

## Sending the GET request

Use the Requests library to send a request to a web page from which you want to scrape the data. In this case, https://books.toscrape.com/. To commence, enter the following:

```python
page = requests.get('https://books.toscrape.com/')
```

## Selecting data

First, create a Beautiful Soup object and pass the page content received from your request during the initialization, including the parser type. As you’re working with an HTML code, select `HTML.parser` as the parser type.

![image](https://user-images.githubusercontent.com/95211181/189277235-ae681699-d475-411a-8bb6-7b3fcb2fc031.png)

By inspecting the elements (right-click and select inspect element) in a browser, you can see that each book title and price are presented inside an `article` element with the class called `product_pod`. Use Beautiful Soup to get all the data inside these elements, and then convert it to a string:

```python
soup = BeautifulSoup(page.content, 'html.parser')
content = soup.find_all(class_='product_pod')
content = str(content)
```

## Processing the data using RegEx

Since the acquired content has a lot of unnecessary data, create two regular expressions to get only the desired data.

![](https://images.prismic.io/oxylabs-sm/YTViYjIyMTItZDczMi00OTVhLTliZDEtY2E2MTZiMDhmMzdh_image3.png?auto=compress,format&rect=0,0,1486,520&w=1486&h=520&fm=webp&q=75)

### Expression # 1
### Finding the pattern

First, inspect the title of the book to find the pattern. You can see above that every title is present after the text `title=` in the format `title=“Titlename”`.

### Generating the expression

Then, create an expression that returns the data inside quotations after the `title=` by specifying `"(.*?)"`.

The first expression is as follows:

```python
re_titles = r'title="(.*?)">'
```

### Expression # 2
### Finding the pattern

First, inspect the price of the book. Every price is present after the text `£` in the format `£=price` before the paragraph tag `</p>`.

### Generating the expression

Then, create an expression that returns the data inside quotations after the `£=` and before the `</p>` by specifying `£(.*?)</p>`.

The second expression is as follows:

```python
re_prices = '£(.*?)</p>'
```

To conclude, use the expressions with `re.findall` to find the substrings matching the patterns. Lastly, save them in the variables `title_list` and `price_list`.

```python
titles_list = re.findall(re_titles, content)
price_list = re.findall(re_prices, content)
```

## Saving the output

To save the output, loop over the pairs for the titles and prices and write them to the `output.txt` file.

```python
with open("output.txt", "w") as f:
   for title, price in zip(titles_list, price_list):
       f.write(title + "\t" + price + "\n")
```

![](https://images.prismic.io/oxylabs-sm/NDQ3OTE2NzItZTQ5MC00YzY5LThiYzAtNDM3MDcwODNkNjBl_image2-1.png?auto=compress,format&rect=0,0,1180,953&w=1180&h=953&fm=webp&q=75)

Putting everything together, this is the complete code that can be run by calling `python demo.py`:

```python
# Importing the required libraries.
import requests
from bs4 import BeautifulSoup
import re

# Requesting the HTML from the web page.
page = requests.get("https://books.toscrape.com/")

# Selecting the data.
soup = BeautifulSoup(page.content, "html.parser")
content = soup.find_all(class_="product_pod")
content = str(content)

# Processing the data using Regular Expressions.
re_titles = r'title="(.*?)">'
titles_list = re.findall(re_titles, content)
re_prices = "£(.*?)</p>"
price_list = re.findall(re_prices, content)

#  Saving the output.
with open("output.txt", "w") as f:
   for title, price in zip(titles_list, price_list):
       f.write(title + "\t" + price + "\n")

```

## Practical use cases

| Use case | What it shows |
| --- | --- |
| Fetching the page | A `requests` GET, with the response handed on for parsing |
| Narrowing with BeautifulSoup | Selecting the region of HTML the expressions will run against |
| Writing the first expression | Finding the repeating pattern, then generalising it |
| Writing the second expression | The same method applied to a second field |
| Extracting the matches | `re.findall` returning the values, and what the groups contain |
| Saving the output | Writing the extracted values out to a file |

## Why choose Oxylabs?

- **Access handled for you:** JavaScript rendering, proxy rotation and traffic challenges are the service's problem, not your code's.
- **Built for scale:** the same infrastructure behind millions of daily requests, with a 195+ country proxy pool underneath.
- **Output you can use:** Markdown, HTML, structured JSON or a screenshot, chosen per request.
- **Pay for results, not attempts:** you are charged for successfully delivered results — see [pricing](https://oxylabs.io/products/web-api/scrape/pricing?utm_source=github&utm_medium=referral&utm_content=regex-web-scraping&groupid=877).
- **Support around the clock:** 24/7 support, trusted by 15,000+ clients globally.

To evaluate our products before purchasing, you may request a free trial by submitting an inquiry. Free trials are subject to approval and involve no upfront commitment.

## FAQ

### Should I parse HTML with regular expressions?

Not the document structure, no — nested tags are not something a regular expression can track reliably. Use a parser to reach the right element, then a regular expression on the text inside it. That combination is what this tutorial demonstrates.

### When is RegEx the better choice?

When the value has a recognisable shape and the surrounding markup does not matter: prices, dates, phone numbers, IDs embedded in a URL or an inline script that a parser sees only as text.

### What is the difference between `re.findall` and `re.search`?

`findall` returns every match as a list, `search` returns the first match as an object you can ask for groups and positions. Use `findall` when you expect many values, `search` when you expect one.

### Why does my expression match nothing?

Usually because the HTML you are matching against is not what you saw in the browser — whitespace differs, attributes are reordered, or the content was added by JavaScript and never appeared in the response at all. Print the fetched HTML and match against that.

### What if the page renders its content in the browser?

Then there is nothing in the response for a pattern to match. Either drive a real browser or let [Web API](https://oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=regex-web-scraping&groupid=877) render the page and return the finished HTML.

## Learn more

- [Web API](https://oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=regex-web-scraping&groupid=877) — managed fetching, rendering and parsing, and its [documentation](https://developers.oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=regex-web-scraping&groupid=877)
- [Python web scraping](https://oxylabs.io/blog/python-web-scraping?utm_source=github&utm_medium=referral&utm_content=regex-web-scraping&groupid=877)
- [Beautiful Soup parsing tutorial](https://github.com/oxylabs/beautiful-soup-parsing-tutorial) — the parser used here
- [Pricing](https://oxylabs.io/products/web-api/scrape/pricing?utm_source=github&utm_medium=referral&utm_content=regex-web-scraping&groupid=877)
- [Web scraping tutorials](https://github.com/oxylabs/web-scraping-tutorials) — the full index of Oxylabs tutorial repositories

## Contacts

If you have questions or need support, reach out at [support@oxylabs.io](mailto:support@oxylabs.io), through live chat on the [Oxylabs Dashboard](https://dashboard.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=regex-web-scraping&groupid=877), or join our [Discord community](https://discord.gg/Pds3gBmKMH). You can also watch on [YouTube](https://www.youtube.com/@oxylabs) and follow Oxylabs on [GitHub](https://github.com/oxylabs). For enterprise inquiries, contact your dedicated account manager.
