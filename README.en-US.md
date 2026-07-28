# Damai
Damai Ticket Purchasing (For educational purposes only)

## Preparation
Currently only supports the Firefox browser.

## Dependencies
- selenium 
- configparser

## Quick Start
**Get cookie**
```
python login.py
```
After running, click login and choose any login method within 30 seconds. QR code scanning is recommended to avoid potential captcha failures.

**Start purchasing**

```
python main.py
```

**Configuration**
```
[APP]
# Ticket target URL
url=https://detail.damai.cn/item.htm?spm=a2oeg.search_category.0.0.2cca2ecbNzwz46&id=632432584423
# Quantity to purchase; please fill in the ticket buyer's information and shipping address before purchasing
buyNum=1
# Session/Date index
date=1
# Ticket grade/SKU index
sku=1
# Enable background running; not recommended. 0 disable 1 enable
backend=1
# Retry on failure. 0 disable 1 enable
retry=0
```
