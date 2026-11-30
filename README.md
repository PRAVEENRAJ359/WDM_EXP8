### EX8 Web Scraping On E-commerce platform using BeautifulSoup
### DATE: 30-11-2026
### AIM: To perform Web Scraping on Amazon using (beautifulsoup) Python.
### Description: 
<div align = "justify">
Web scraping is the process of extracting data from various websites and parsing it. In other words, it’s a technique 
to extract unstructured data and store that data either in a local file or in a database. 
There are many ways to collect data that involve a huge amount of hard work and consume a lot of time. Web scraping can save programmers many hours. Beautiful Soup is a Python web scraping library that allows us to parse and scrape HTML and XML pages. 
One can search, navigate, and modify data using a parser. It’s versatile and saves a lot of time.
<p>The basic steps involved in web scraping are:
<p>1) Loading the document (HTML content)
<p>2) Parsing the document
<p>3) Extraction
<p>4) Transformation

### Procedure:

1) Import necessary libraries (requests, BeautifulSoup, re, matplotlib.pyplot).
2) Define convert_price_to_float(price) Function: to Remove non-numeric characters from a price string and convert it to a float.
3) Define get_amazon_products(search_query) Function: to Scrape Amazon for product information based on the search query.
4) Fetch and parse the HTML content then Extract product names and prices from the search results and Sort product information based on converted prices in ascending order.
5) Return sorted product data as a list of dictionaries.
6) Call get_amazon_products(search_query) to get product data based on the user's search query.
7) Check if products are found; if not, display "No products found."
8) Visualize Product Data using a Bar Chart

### Program:
```PYTHON
import requests
from bs4 import BeautifulSoup
import re
import matplotlib.pyplot as plt

def convert_price_to_float(price):
    price = re.sub(r'[^\d.]', '', price)
    return float(price) if price else 0.0

def get_amazon_products(search_query):
    base_url = 'https://www.amazon.in'
    headers = {
        'User-Agent': 'Mozilla/5.0'
    }

    search_query = search_query.replace(' ', '+')
    url = f'{base_url}/s?k={search_query}'

    response = requests.get(url, headers=headers)
    products_data = []

    if response.status_code == 200:
        soup = BeautifulSoup(response.text, 'html.parser')

        products = soup.find_all(
            'div', {'data-component-type': 's-search-result'}
        )

        for product in products:
            name = product.find('h2')
            price = product.find('span', class_='a-offscreen')

            if name and price:
                products_data.append({
                    'Product': name.get_text(strip=True),
                    'Price': price.get_text(strip=True)
                })

    return sorted(products_data,
                  key=lambda x: convert_price_to_float(x['Price']))

search_query = input('Enter product to search on Amazon: ')
products = get_amazon_products(search_query)

if products:
    for product in products:
        print(product['Product'], '-', product['Price'])

    product_names = [p['Product'][:30] for p in products]
    product_prices = [convert_price_to_float(p['Price'])
                      for p in products]

    plt.figure(figsize=(10, 6))
    plt.barh(range(len(product_prices)),
             product_prices, color='skyblue')
    plt.xlabel('Price')
    plt.ylabel('Product')
    plt.title(f'Products and Prices on Amazon for {search_query.capitalize()}')
    plt.yticks(range(len(product_prices)), product_names)
    plt.tight_layout()
    plt.show()

else:
    print('No products found.')

```

### Output:
<img width="1755" height="388" alt="image" src="https://github.com/user-attachments/assets/5f1a89ae-63c5-42b7-8304-59c15900d2a6" />
<img width="1387" height="755" alt="image" src="https://github.com/user-attachments/assets/601900e1-fd88-4599-af89-84b46032eec8" />

### Result:
Thus, the web scraping of product details from Amazon using BeautifulSoup in Python was performed successfully. The product names and prices were extracted, sorted in ascending order based on price, and represented using a bar chart.

