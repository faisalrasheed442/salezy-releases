---
title: Salezy user guide
description: Everything you need to run a shop counter with Salezy, from installing it and making your first bill to stock, customers' credit, suppliers, reports, printers, languages and backups. Written for shop owners and counter staff who have never used it.
---

# Salezy user guide

Salezy is billing and point-of-sale software for small shops: general stores, medical stores, clothing and fabric
shops, mini supermarkets and mobile shops. It runs on one computer at the counter, works with a barcode scanner and a
receipt printer, and keeps everything on that computer.

Running the shop needs no internet. Salezy uses the internet for only two things: checking for and downloading updates,
and opening WhatsApp when you choose to send a bill that way. There is no account to sign up for and no subscription.

This guide takes you from nothing to your first bill, then explains every part of the app. If you are setting up for
the first time, read **Part 1** and **Part 2**. The rest is there when you need it.

In the pictures, **blue numbered boxes** show what to click. The numbers match the steps under each picture. Everything
shown is demo content: the shop, its products, customers, suppliers and sales are made up.

## Contents

**Part 1. Get started**
1. [What you need](#1-what-you-need)
2. [Install Salezy](#2-install-salezy)
3. [The first start](#3-the-first-start)
4. [Logging in](#4-logging-in)
5. [A tour of the counter](#5-a-tour-of-the-counter)

**Part 2. Make a bill**
6. [Add items: scan or search](#6-add-items-scan-or-search)
7. [Change a quantity, sell loose, or remove a line](#7-change-a-quantity-sell-loose-or-remove-a-line)
8. [Discounts](#8-discounts)
9. [Choose the customer](#9-choose-the-customer)
10. [Take payment](#10-take-payment)
11. [Sell on credit (udhaar)](#11-sell-on-credit-udhaar)
12. [Hold a bill and recall it](#12-hold-a-bill-and-recall-it)
13. [Quick items: things without a barcode](#13-quick-items-things-without-a-barcode)
14. [Check a price without selling](#14-check-a-price-without-selling)
15. [Retail and wholesale prices](#15-retail-and-wholesale-prices)
16. [Quotations and delivery challans](#16-quotations-and-delivery-challans)
17. [Use a phone as the barcode scanner](#17-use-a-phone-as-the-barcode-scanner)
18. [The customer display](#18-the-customer-display)

**Part 3. Medical stores and clothing shops**
19. [Batches and expiry](#19-batches-and-expiry)
20. [Prescriptions and substitutes](#20-prescriptions-and-substitutes)
21. [Sizes, colours and selling by the metre](#21-sizes-colours-and-selling-by-the-metre)

**Part 4. After the sale**
22. [Find a bill and reprint it](#22-find-a-bill-and-reprint-it)
23. [Returns](#23-returns)
24. [Edit or cancel a bill](#24-edit-or-cancel-a-bill)
25. [Send a bill as a PDF or on WhatsApp](#25-send-a-bill-as-a-pdf-or-on-whatsapp)

**Part 5. Stock, customers and suppliers**
26. [The Products screen](#26-the-products-screen)
27. [Add or edit a product](#27-add-or-edit-a-product)
28. [Correct the stock](#28-correct-the-stock)
29. [Barcode labels](#29-barcode-labels)
30. [Import and export products](#30-import-and-export-products)
31. [Customers and their credit](#31-customers-and-their-credit)
32. [Receive a payment from a customer](#32-receive-a-payment-from-a-customer)
33. [Purchases: stock from suppliers](#33-purchases-stock-from-suppliers)
34. [Enter a supplier's invoice](#34-enter-a-suppliers-invoice)
35. [Pay a supplier or return goods](#35-pay-a-supplier-or-return-goods)
36. [Expenses](#36-expenses)

**Part 6. Money and reports**
37. [Reports](#37-reports)
38. [Close the day](#38-close-the-day)

**Part 7. Settings**
39. [Shop details and billing](#39-shop-details-and-billing)
40. [Users and PINs](#40-users-and-pins)
41. [The receipt printer](#41-the-receipt-printer)
42. [A payment QR on the receipt](#42-a-payment-qr-on-the-receipt)
43. [Phone scanner settings](#43-phone-scanner-settings)
44. [Light and dark, and languages](#44-light-and-dark-and-languages)

**Part 8. Help and upkeep**
45. [Updates](#45-updates)
46. [Your data and backups](#46-your-data-and-backups)
47. [Keyboard shortcuts](#47-keyboard-shortcuts)
48. [If something goes wrong](#48-if-something-goes-wrong)
49. [Uninstalling](#49-uninstalling)
50. [Words you will see](#50-words-you-will-see)
51. [Get help](#51-get-help)

---

# Part 1. Get started

## 1. What you need

- **A computer for the counter:** Windows 10 or 11, 64-bit. Any ordinary office PC or laptop is enough. Salezy also
  runs on 64-bit Linux.
- **A barcode scanner (optional):** any USB scanner that types the number like a keyboard. You can also use a phone's
  camera as the scanner (see [section 17](#17-use-a-phone-as-the-barcode-scanner)), or type and search instead.
- **A receipt printer (optional):** a 58 mm or 80 mm thermal printer, connected by USB, network cable or serial, or any
  printer that has a Windows driver. Without a printer you can still bill, and preview receipts on screen.
- **No internet** is needed to run the shop. You need it only to download Salezy, to get updates and to send a bill on
  WhatsApp.

## 2. Install Salezy

**On Windows**

1. Download **SalezySetup.exe** from [zylio.net/software/salezy](https://zylio.net/software/salezy).
2. Open it. Windows asks for permission to install; click **Yes**.
3. If Windows shows **"Windows protected your PC"**, click **More info**, then **Run anyway**. Windows shows this because
   Salezy's installer is not code-signed yet, so Windows does not recognise the publisher.
4. Tick **Create a desktop shortcut** if you want one, follow the installer, and click **Finish**. Leave **Launch
   Salezy** ticked to open it straight away.

Salezy is then in the Start menu, and on the desktop if you asked for the shortcut.

**On Linux**

1. Download **Salezy-x86_64.AppImage** from [zylio.net/software/salezy](https://zylio.net/software/salezy).
2. Make it runnable: right-click it, open **Properties**, and allow it to run as a program. Or run
   `chmod +x Salezy-x86_64.AppImage` in a terminal.
3. Double-click it to start Salezy.

## 3. The first start

The first time Salezy opens, it asks for a few details about your shop.

![The first start: language, currency, shop name, shop type, receipt paper and printer](images/setup.png)

1. **Language:** the language of the whole app. You can change it later.
2. **Currency:** pick yours from the list. It sets the symbol and how many decimals are shown.
3. **Shop name (printed on receipts):** required. Add the phone and address next to it if you want them on receipts.
4. **What kind of shop?** This turns on the right features: a medical store gets batches, expiry and prescriptions; a
   clothing shop gets sizes, colours and selling by the metre; a sanitary and hardware shop gets pipes and fittings by
   inch size and class, sold by the whole length or cut by the foot. With the sample box ticked, a sanitary shop starts
   with sample pipes, fittings and fixtures and two contractors.
5. **Receipt paper width (mm):** 58 or 80, the width of your printer's paper.
6. **Receipt printer:** pick one now or later in Settings. **No printer yet** is fine.
7. **Keep the sample products and customers so I can explore first:** tick this to try Salezy with demo products. Leave
   it unticked to start with an empty shop.
8. Click **Start billing**.

**Skip** keeps the sample products and opens the app; you can fill in your details later in **Settings** (Ctrl+8).
When you are ready for your own products, **Settings → Backup & restore → Clear products and sample data…** removes
the samples in one go (see [section 46](#46-your-data-and-backups)).

## 4. Logging in

Login is off until you add a user with a PIN (see [section 40](#40-users-and-pins)). Once there is one, Salezy asks who
is at the counter every time it starts.

![The login: a button for each person, the PIN and a number pad](images/login.png)

1. Click your name, or press **Alt+1**, **Alt+2** and so on.
2. Type your PIN on the keyboard, or tap the number keys on a touch screen.
3. Click **Login**, or press **Enter**.

Click your name in the top right of the app, or press **Ctrl+Shift+L**, to hand the counter to someone else without
closing the bill in progress.

## 5. A tour of the counter

Salezy opens on **New bill**, the counter screen. This is where you spend most of the day.

![The counter: the screens along the top, the search box, the bill, the total and the payment keys](images/tour.png)

1. **The screens**, along the top. Each tab shows its shortcut: **F2** for New bill, then **Ctrl+2** for Bills,
   **Ctrl+3** Quotes, and so on. On the right are the phone scanner, light/dark, and the person logged in.
2. **The search box.** The cursor always comes back here. Scan a barcode or type part of a name.
3. **The bill.** Each line shows the item, its batch and expiry (in a medical store), quantity, price, discount and
   amount. Dates in amber expire within 90 days; dates in red have passed.
4. **The total**, set like a receipt: the amount to pay, the subtotal, discount and round-off, then the customer (F6)
   and the prescription (Ctrl+R).
5. **Cash** (F9): the one blue key. It takes the exact amount in cash and saves the bill.
6. **Quick items:** buttons for things that have no barcode, like loose sugar or bread.
7. **The key strip** at the bottom lists the shortcuts for this screen.

Below Cash are **Card / Udhaar / Split** (F10) for card, wallet, credit or part payment, **Hold** (F7), **Recall** (F8, with the number of bills on hold),
**Discount** (F11) and **Clear** (Ctrl+Shift+N).

---

# Part 2. Make a bill

## 6. Add items: scan or search

![Typing part of a name: the matching items appear under the search box](images/search.png)

1. Scan the barcode. The item is added to the bill at once. Scan it again to add one more.
2. Or type part of the name, the short code or the generic name. A list appears; use the **↑** and **↓** keys and press
   **Enter**, or click an item.

To add several at once, type the quantity and a star before scanning or searching: `3*` then scan adds three.

If you scan something Salezy does not know, it says so. Press **Ctrl+N** to add it as a new product there and then.

## 7. Change a quantity, sell loose, or remove a line

Click a line, or move to it with the arrow keys, then:

- **+** and **−** add or take away one.
- **F4** or **Enter** opens the quantity.
- **Del** removes the line. **Ctrl+Z** undoes the last change.
- **Ctrl+E** changes the price of this line by hand.

![Changing the quantity: strips or loose tablets](images/quantity.png)

1. Type the quantity and click **OK**. For a medicine sold by the strip and by the tablet, choose **strips** or
   **tablets** (Alt+1 or Alt+2): Salezy works out the price per tablet and keeps the stock exact.

## 8. Discounts

- **F5** gives a discount on the line you are on.
- **Discount** (F11) gives a discount on the whole bill.

![A discount on one line](images/discount.png)

1. Type a percentage like `10%`, or an amount like `50`, and click **OK**. Type `0` to remove a discount.

Prescription-only medicines cannot be discounted.

## 9. Choose the customer

A bill is for a walk-in customer unless you choose one. Press **F6**, or click the customer row under the total.

![Choosing the customer](images/customer.png)

1. Type part of the name or phone number, pick the customer and click **Select**. **New customer** (Ctrl+N) adds one;
   **Walk-in** (Ctrl+W) goes back to no customer.
2. To put a walk-in customer's name on the bill without adding them to your customers, type the name and press
   **Walk-in** (Ctrl+W). The receipt and the invoice show it, and you can find the bill by that name on the Bills
   screen. A walk-in customer still cannot buy on credit.

The customer's dues show under their name, and a customer can be set to get wholesale prices (see
[section 15](#15-retail-and-wholesale-prices)).

## 10. Take payment

For the most common sale, press **Cash** (F9): the bill is paid in exact cash and saved. For card, wallet, credit or
part payment, press **Card / Udhaar / Split** (F10).

![Taking payment: the way they pay, the amount received and the change](images/payment.png)

1. Choose how they pay: **Cash**, **Card**, **Wallet / UPI** or **Credit (Udhaar)**. Alt+1 to Alt+4 do the same.
2. For cash, type the **Amount received**. Salezy shows the change to give back.
3. Or click one of the quick amounts, such as **Exact** or the next round note: the next 500, 1,000 and 5,000 in
   rupees; in other currencies the notes that suit the bill (a $53 bill offers $55, $60 and $100).
4. Tick **Print receipt** (Alt+P) to print it.
5. Click **Complete sale**, or press **Enter**.

For card and wallet payments you can type a reference, such as the last 4 digits of the card. If the customer pays less
than the total, tick **Put the rest of this bill on the customer's credit (udhaar)**: what they paid is taken, and the
rest goes on their credit. This needs a customer (F6); a walk-in customer must pay the full amount.

In shops that do not bill in Pakistani or Indian rupees, Salezy says **Credit** instead of Udhaar, **Wallet** instead
of Wallet / UPI, and **List price** instead of MRP.

After saving, the bill number and total appear under the keys, and **Ctrl+P** reprints that last bill.

## 11. Sell on credit (udhaar)

Choose the customer first (F6). A walk-in customer cannot buy on credit.

![The whole bill on credit, with the customer's new total due](images/credit.png)

1. In **Card / Udhaar / Split** (F10), choose **Credit (Udhaar)**.
2. Salezy shows what the customer will owe after this bill.
3. Click **Complete sale**.

Everything the customer owes is in their ledger on the Customers screen (see [section 31](#31-customers-and-their-credit)).

## 12. Hold a bill and recall it

When a customer steps away, press **Hold** (F7). The bill is parked and the counter is free for the next person. Held
bills do not touch the stock.

![The held bills, newest last](images/recall.png)

1. Press **Recall** (F8), pick the bill and click **Recall**. **Discard** (Del) throws a held bill away.

If there is already a bill in progress, Salezy holds it first, so nothing is lost.

## 13. Quick items: things without a barcode

The quick items under the bill are buttons for loose goods and counter items. **Top** shows what you sell most.

![Quick items: the categories and the item buttons](images/quick-items.png)

1. Click a category to see its items.
2. Click an item to add one to the bill.

**Ctrl+Q** hides or shows the quick items.

## 14. Check a price without selling

Press **F3** when a customer asks "how much is this?".

![A price check: the price and stock, with nothing added to the bill](images/price-check.png)

1. Scan the item or type its name.
2. The price shows in large figures, with the stock, MRP, expiry and barcode under it. Nothing is added to the bill.

## 15. Retail and wholesale prices

Each product can have a wholesale price as well as its sale price. Press **Ctrl+Shift+W** to switch the whole bill
between them.

![The bill in wholesale prices](images/wholesale.png)

1. The label above the bill shows **Retail prices** or **Wholesale prices**.

A customer can be set to get wholesale prices automatically (edit the customer on the Customers screen). A line whose
price you changed by hand keeps that price when you switch.

## 16. Quotations and delivery challans

At the counter, with items on the bill:

- **Ctrl+Shift+Q** saves it as a **quotation**: a price for the customer, with a date it is valid until. Nothing leaves
  stock.
- **Ctrl+Shift+C** saves it as a **delivery challan**: the goods leave stock now, and the bill follows later.

![Saving a quotation](images/save-quote.png)

1. Set **Valid until** (or leave it blank for no end date), add a note if you like, and click **OK**. It prints, and
   the counter is cleared.

The **Quotes** screen (Ctrl+3) lists them all.

![The Quotes screen: quotations and challans, and the selected one](images/quotes.png)

1. Select one and click **Turn into a bill** (or press Enter) to load it at the counter, then take payment as usual.

A document can become a bill only once. A quotation keeps the prices it was given, even if you change prices later. An
expired quotation is shown as **Expired** and asks you to confirm before you use it. A challan's goods are not taken
from stock a second time when it is billed.

## 17. Use a phone as the barcode scanner

A phone on the shop's Wi-Fi can scan barcodes with its camera and add them to the bill on the counter. It works only on
the shop's own network; nothing goes over the internet.

Turn it on once in **Settings** (see [section 43](#43-phone-scanner-settings)), or press **Ctrl+Shift+S** at the counter,
or click the phone button in the top bar.

![Pairing a phone: the QR code and the six-digit code](images/phone-pairing.png)

1. Point the phone's camera at the QR code, or type the address shown under it into the phone's browser.
2. Type the six-digit code on the phone and tap **Connect**.

![The phone: connect, point at a barcode, added to the bill](images/phone.png)

On the phone, tap **Start the camera** and hold the barcode inside the corners. Each item scanned appears on the bill
at the counter. Holding the same label in front of the camera adds it only once; move it away and back to add another.
You can also type a number on the phone and tap **Add**.

The first time, the phone warns that the counter's certificate is not trusted. Choose to continue: the certificate is
the counter computer's own, and phones only allow the camera on a secure address.

**Stop and disconnect** in the pairing window turns it off and disconnects the phone.

## 18. The customer display

If the counter has a second screen facing the customer, press **Ctrl+Shift+D**. A window opens with the lines of the bill
and a very large total.

![The customer display: the lines of the bill and the total](images/customer-display.png)

Drag it onto the second screen. Press **Ctrl+Shift+D** again to hide it.

---

# Part 3. Medical stores and clothing shops

## 19. Batches and expiry

In a medical store, each delivery of a medicine is a **batch** with its own expiry date. Salezy sells the batch that
expires first (FEFO: first expiry, first out), and a sale bigger than one batch is taken from the next one.

![Choosing a batch: the earliest expiry is at the top](images/batch.png)

1. To sell from a different batch, click the line and press **Ctrl+B**, pick the batch and click **Use batch**.

An expired item asks you to confirm before it is added. **Expiring ≤ 90 days** on the Reports screen lists what is
coming up.

## 20. Prescriptions and substitutes

A product marked as prescription-only (scheduled) needs the doctor's name before the bill can be saved.

![The prescription details](images/rx.png)

1. Type the **Doctor** name.
2. Type the **Patient** name if you want it on the receipt.
3. Click **Continue**.

**Ctrl+R** opens the prescription details at any time. The doctor and patient show under the total and print on the
receipt.

**Ctrl+G** shows substitutes for the line you are on: other medicines with the same generic name (salt). Set the
generic name on each product to use it.

## 21. Sizes, colours and selling by the metre

In a clothing shop, a style such as a polo shirt has one product for each size and colour, each with its own stock.
Fabric and ribbon are sold by the metre or yard, with decimals.

![A clothing shop's bill: fabric by the metre and shirts by size and colour](images/clothing.png)

1. Fabric shows the metres sold, for example **2.5**.

When you scan or pick a style, Salezy asks which one:

![Picking a size and colour, with the stock of each](images/variant-pick.png)

1. Click the size and colour, then **Add to bill**.

To set up the sizes and colours, see [section 27](#27-add-or-edit-a-product).

**Sanitary and hardware shops** use the same sizes for pipes and fittings. A style such as **UPVC Pipe** has one
product for each size and class, for example 1" SCH 40 or 4" Class B, and the picker lists the sizes in order: ½", ¾",
1", 1¼" and so on up to 10". A pipe is priced per length (for example a 20 ft length) and can also be cut: press **F4**
on the line, choose the feet, and type how many. Seven feet of a 20 ft length takes 0.35 of a length out of stock and
charges seven times the price per foot. Searching `4 inch`, `4"` or `4in` finds the 4" items, and `1/2` finds ½".
Contractors are customers on the wholesale price, so their bills use your contractor rate and can go on credit.

---

# Part 4. After the sale

## 22. Find a bill and reprint it

The **Bills** screen (Ctrl+2) lists every bill, with the selected one shown as its receipt.

![The Bills screen: the bills of the day and the selected bill's receipt](images/bills.png)

1. Choose the days to show: **Today**, **Yesterday**, **7 days**, **30 days** or **All**. You can also filter by status
   and search by bill number, customer or serial number (Ctrl+F).
2. Click a bill to see its receipt.
3. **Reprint** (Ctrl+P) prints it again, marked as a copy.
4. **Return** (Ctrl+R): see [section 23](#23-returns).
5. **Edit** (F4): see [section 24](#24-edit-or-cancel-a-bill).
6. **Cancel** (Ctrl+Del): see [section 24](#24-edit-or-cancel-a-bill).
7. **Save PDF** (Ctrl+Shift+P): see [section 25](#25-send-a-bill-as-a-pdf-or-on-whatsapp).
8. **WhatsApp** (Ctrl+W): see [section 25](#25-send-a-bill-as-a-pdf-or-on-whatsapp).

## 23. Returns

Select the bill on the Bills screen and click **Return** (Ctrl+R).

![Returning items from a bill](images/return.png)

1. Type how many of each item are coming back. Salezy will not let you return more than was sold, counting earlier
   returns.
2. Choose **Refund cash** (Alt+1) or **Add to customer credit** (Alt+2), add a reason if you like, and click
   **Save return**.

The items go back into stock, into the batch they came from.

## 24. Edit or cancel a bill

- **Edit** (F4) opens the bill at the counter. Change it and save with **Cash** (F9) or **Card / Udhaar / Split** (F10). The stock is
  corrected.
- **Cancel** (Ctrl+Del) cancels a bill with a reason. Its items go back into stock, and it stays in the list marked
  **Cancelled**.

Only an admin can edit or cancel a bill.

## 25. Send a bill as a PDF or on WhatsApp

- **Save PDF** (Ctrl+Shift+P) saves the bill as a full-page invoice PDF (A5, or A4 if you choose it in Settings →
  Tax invoice) you can email, share or print on an ordinary printer.
- **WhatsApp** (Ctrl+W) opens WhatsApp in your browser with a summary of the bill, addressed to the customer's phone
  number. You then press send in WhatsApp. This one needs the internet.

---

# Part 5. Stock, customers and suppliers

## 26. The Products screen

**Products** (Ctrl+4) lists everything you sell, with its stock, cost, price, MRP and the next expiry.

![The Products screen](images/products.png)

1. **New product** (Ctrl+N) adds one: see [section 27](#27-add-or-edit-a-product).
2. Search by name, generic name, barcode or code (Ctrl+F). The buttons above the list show only low stock, expiring,
   on offer, prescription-only or inactive products.
3. Double-click a product, or press **Enter**, to edit it.
4. **Adjust stock** (Ctrl+Shift+A): see [section 28](#28-correct-the-stock).
5. **Labels** (Ctrl+L): see [section 29](#29-barcode-labels).
6. **Delete** (Del) removes the selected products, with their batches and stock. A product that is already on a bill,
   purchase or quotation is hidden instead, with its stock set to 0, so those records stay as they were; you find it
   under **Inactive**. Its barcode and short code are freed for the product that replaces it.

Stock in amber is at or under its low-stock alert.

## 27. Add or edit a product

![Editing a product](images/product.png)

Fill in what you need; only the **Name** and **Sale price** are required. The rest:

- **Barcode** (scan it into the box), **Short code** (a few letters to type at the counter, like `PAN`), **Category** and
  **Unit**.
- **Cost price**, **Sale price**, **Wholesale price** and **MRP**. Profit in the reports uses the cost.
- **Stock quantity** and **Low-stock alert at**.
- In a medical store: the **Generic / salt name**, **Loose units per pack** (for example 10 tablets in a strip), the
  batch and expiry, and **Scheduled / prescription-only drug**. A medicine kept in several batches shows them in a
  table: change a batch's number, expiry or quantity there, **Add batch** for a new one, or **Remove batch**. The stock
  is the total of the batches.
- In a clothing shop: type the sizes and colours (comma separated) to create one product for each combination.
- In a sanitary and hardware shop: the units include **length**, **ft** and **set**. Set **Feet or metres per length**
  (for example 20) and the **Cut unit** (ft or meter) to sell a pipe whole or cut. Type the sizes and the classes or
  types (comma separated), for example `½", ¾", 1"` and `SCH 40, SCH 80`, to create one product for each combination.
  Each size starts at the style's price; open it to set its own price.
- An **Offer price** with an end date, **Ask for serial / IMEI number on every sale** for phones and electronics, and
  **Active** (an inactive product does not appear when billing).
- With tax invoices turned on (see [section 39](#39-shop-details-and-billing)): the **HSN / SAC** code (India) or
  **HS code**, printed on the tax invoice. Typing a code in the Products search finds every product filed under it.

1. Click **Save product**.

The form scrolls when it is taller than your screen.

## 28. Correct the stock

Select the product and click **Adjust stock** (Ctrl+Shift+A).

![Setting the stock of a product](images/adjust-stock.png)

1. Type the quantity you actually have and click **OK**.

A medicine kept in batches is corrected batch by batch in the product itself (see
[section 27](#27-add-or-edit-a-product)), and new stock comes in through purchases (see
[section 34](#34-enter-a-suppliers-invoice)).

## 29. Barcode labels

Select the products and click **Labels** (Ctrl+L).

![Printing barcode labels](images/labels.png)

Set how many labels per product, the label size in millimetres, and which price to show; the preview updates as you go.

1. **Print…** sends them to a label printer.
2. **Save PDF…** makes an A4 sheet of labels to print on any printer.

## 30. Import and export products

The **Import / export** menu on the Products screen exports every product to a spreadsheet file (Ctrl+E) and imports products from
one (Ctrl+I). A file exported from Salezy can be edited and imported again: products with the same barcode or name are
updated, and new ones are added.

## 31. Customers and their credit

**Customers** (Ctrl+5) lists your customers with what each one owes.

![The Customers screen: the list, what the selected customer owes, and their ledger](images/customers.png)

1. Click a customer.
2. **Receive payment** (F9): see [section 32](#32-receive-a-payment-from-a-customer).
3. **New bill for customer** opens the counter with this customer already chosen.
4. The **Ledger** shows every bill, payment and balance correction, with the date and amounts. **Ctrl+L** moves into
   it, so you can pick a line with the arrow keys.

If a payment was recorded by mistake, pick it in the ledger and press **Cancel payment** (Ctrl+X), then give a reason.
The customer owes that amount again, and the payment stays in the ledger, struck through and marked **cancelled**. A
cancelled cash payment no longer counts in day close, the cash book or the accountant export, so the drawer still
matches. With no line picked, Ctrl+X offers the newest payment. A payment taken with a bill is cancelled with the bill
(see [section 24](#24-edit-or-cancel-a-bill)).

If the balance itself is wrong, for example an old notebook total typed in wrongly, an admin can press **Adjust
balance** (Ctrl+B): either set the balance to a figure, or add or subtract an amount, and give a reason. The correction
is its own line in the ledger, so the history stays honest. It is never counted as cash.

Only an admin can cancel a payment or adjust a balance.

**New customer** (Ctrl+N) adds a customer, and **Edit** (F4) changes their name, phone, address and whether they get
wholesale prices. With tax invoices turned on, a customer can also have a **tax number** (GSTIN, NTN or STRN) and a
**state code**; both print on their invoices, and in India a customer from another state is charged IGST.

## 32. Receive a payment from a customer

![Receiving a payment against what a customer owes](images/receive-payment.png)

1. Type the amount received (Salezy fills in what they owe), add a note if you like, and click **Receive**. The payment
   appears in their ledger and lowers what they owe.

If the amount is more than they owe, Salezy says so first, because the extra would be left with you as an advance
(their balance shows as **Advance**). Press **Enter** again to record it on purpose, or correct the amount.

## 33. Purchases: stock from suppliers

**Purchases** (Ctrl+6) lists the invoices from your suppliers, with what you still owe on each.

![The Purchases screen: invoices from suppliers and the selected one](images/purchases.png)

1. **New purchase** (Ctrl+N): see [section 34](#34-enter-a-suppliers-invoice).
2. **Pay supplier** (F9): see [section 35](#35-pay-a-supplier-or-return-goods).
3. **Return to supplier** (Ctrl+R): see [section 35](#35-pay-a-supplier-or-return-goods).
4. **Supplier ledger** (Ctrl+L): every invoice, payment and return for the selected invoice's supplier, with the running
   balance.

Purchases, Reports, Settings and Expenses open only for an admin.

## 34. Enter a supplier's invoice

![Entering a supplier's invoice line by line](images/purchase-entry.png)

1. Choose the supplier, or type a new name.
2. Type the invoice number. The date is today; change it if the invoice is older.
3. Scan or search each item. For each one, type the quantity, cost and MRP, and in a medical store the batch and expiry.
   **Del** removes the selected line.
4. Click **Save purchase** (Ctrl+S).

The stock goes up straight away. In **Paid now**, type what you paid the supplier on the spot. Leave it blank if you
have not paid yet: the whole invoice is then owed, and shows on the Purchases screen until you pay it.

## 35. Pay a supplier or return goods

![Paying a supplier](images/pay-supplier.png)

1. Select the supplier's invoice, click **Pay supplier** (F9), check the amount, choose how you paid, and click **OK**.
   The payment settles the oldest unpaid invoice first. A cash payment is taken out of the drawer at day close.

Paying more than you owe asks first, and the extra is recorded as an advance only when you press **Enter** again. A
payment made by mistake is cancelled in the **Supplier ledger** (Ctrl+L): pick it, press **Cancel payment** (Ctrl+X)
and give a reason. You owe that amount again, the invoices it paid are open again, and it leaves the drawer count. Only
an admin can cancel a payment.

**Return to supplier** (Ctrl+R) sends goods back against an invoice: pick the quantities and give a reason. The stock
leaves the batch it came in, and what you owe goes down.

## 36. Expenses

**Expenses** (Ctrl+9) records money that leaves the shop for anything other than stock: rent, bills, tea, transport.

![The Expenses screen and the cash book](images/expenses.png)

1. Click **New expense** (Ctrl+N).

![A new expense](images/expense.png)

1. Type the amount, choose what it was for and whether it came from the drawer or the bank, and click **Save expense**.

A cash expense comes out of the expected cash at day close. The **cash book** on the right shows, day by day, what came
in and what went out of the drawer.

---

# Part 6. Money and reports

## 37. Reports

**Reports** (Ctrl+7) shows how the shop is doing.

![Reports: sales, profit, returns and dues, with the sales by day](images/reports.png)

1. Choose the period: **Today**, **7 days**, **30 days** or **This month**.
2. **Day close** (Ctrl+Shift+Z): see [section 38](#38-close-the-day).
3. **Export CSV** (Ctrl+E) saves the tab you are looking at as a spreadsheet file.

At the top are the sales, bills, profit (sale minus cost), returns, payments by type and the total dues. The tabs below
are: Sales by day, Top items, Low stock, Expiring ≤ 90 days, Dues, Payables (what you owe suppliers), Returns,
Expenses, Cash book and Day closes. **Ctrl+Tab** moves to the next tab.

### Accountant export

**Accountant export** (Ctrl+Shift+E) gives your accountant the books for a period without anyone retyping a bill.

1. Choose the dates (**From** and **To**), or click **This month** or **Last month**.
2. Choose the **Format**:
   - **Tally XML** makes one file that Tally imports: sales, credit notes for returns, purchases, debit notes for goods
     sent back, receipts of dues, and payments to suppliers and for expenses. The ledgers it needs (Cash, Bank, Sales,
     Purchases, Output CGST, Output SGST, Output IGST, each customer and supplier) are in the file too, under Tally's
     usual groups.
   - **CSV files** makes a folder of spreadsheet files: a summary, every bill, every item sold with its HSN code, the
     tax by rate (sales, credit notes and the net), and every other voucher.
3. Click **Export…** and choose where to save it.

The window shows how many bills and how much in sales, returns, purchases and expenses the period holds before you
save. The sales total is the same as the Reports screen's for those dates. A cancelled bill goes in as cancelled, so the
bill numbers have no hole, and a return goes in as a credit note, never as a negative sale. Your tax numbers and your
customers' are in the file. Exporting the same dates again gives exactly the same file.

In Tally, use **Import > Transactions** (Tally ERP 9: **Import of Data > Vouchers**) and choose the file. If Tally
reports a ledger that does not exist, import the same file once with **Import > Masters** first.

### Analytics: is the shop growing?

**Analytics** (Ctrl+0, or the **Analytics** button on Reports) shows how this month and this year compare with
before, so you no longer need to copy your sales into Excel to draw a chart. Only an admin can open it.

![Analytics: this month and this year against before, and the months beside last year](images/analytics.png)

1. **Sales** or **Profit** (Ctrl+M) chooses what the cards, the chart and the rankings show. Profit is the sale less
   what the goods cost on the day you sold them, less the margin a return gives back. If your financial year does not
   start in January, **Calendar year** or **Financial year** (Ctrl+Y) chooses which year the chart and the 5-year view
   use.
2. The four cards: this month against last month, this month against the same month last year, this financial year
   against last (or the last 12 months, when your year starts in January), and this year against last year. Each shows
   the amount, the change in money and in per cent, green when up and red when down. Under them: this month's bills,
   average bill, items sold and returns, each against last month.
3. **By month** draws the months of this year beside the same months last year, with the change under each month.
   Last year is light indigo and this year a stronger indigo; the month you are looking at is drawn in full indigo.
   Click a month or use the **←** and **→** keys to pick another, and
   the line under the chart gives its figures. The table below has every month with its bills, average bill, items
   sold and returns. **5 years** does the same for whole years.
4. **Export** (Ctrl+E) saves an Excel workbook for your accountant: a summary, the months, the five years, products,
   categories, customers, cashiers and the stock that is not moving, with real numbers Excel can add up. Choose CSV in
   the save window to save just the tab you are on. **Save PDF** (Ctrl+P) makes a printable summary with both charts and
   the top sellers.

A month or year that is still running is compared like for like: on 5 November, this month means 1 to 5 November and
last month means 1 to 5 October, not the whole of October. The numbers are the same as the Reports screen's: a
cancelled or held bill never counts, and a return counts on the day the goods came back.

![Analytics rankings: the products growing fastest this year](images/analytics-rankings.png)

The **Products**, **Categories**, **Customers** and **Cashiers** tabs rank them for a period:

1. Pick the period (Ctrl+J): **This month**, **Last month**, **This year**, **Last year** or **Last 12 months**. Each
   is compared with the period before it, like for like.
2. Pick the list (Ctrl+L):
   - **Top sellers**: the most sales (or profit) in the period, with each one's share of the total.
   - **Growing** and **Falling**: the biggest rise and the biggest drop against the period before. A customer who
     stopped buying shows at the top of **Falling**.
   - **Slow movers** (products): in stock and selling, but so slowly that the stock will last longest. **Days of
     stock** is how long what you hold lasts at this period's pace.
   - **Dead stock** (products): in stock and not one sold in the period, the most money tied up first, with the day
     each last sold.

Push the growing ones, find out why the falling ones fell, and stop buying the dead stock.

## 38. Close the day

At the end of the day, count the cash in the drawer and press **Day close** on the Reports screen.

![Closing the day: what should be in the drawer, and what you counted](images/day-close.png)

1. Check the **Opening cash**: what was in the drawer at the start of the day.
2. Type the **Counted cash**. Salezy shows the difference from what the bills, payments, refunds and expenses say
   should be there.
3. Add a note about any difference, and click **Close day and print**.

The day close prints as a Z report and is kept in **Day closes** on the Reports screen. Only an admin can close the day.

---

# Part 7. Settings

**Settings** (Ctrl+8) holds everything about your shop. Change what you need and click **Save** (Ctrl+S).

## 39. Shop details and billing

![Settings: shop profile and billing](images/settings-shop.png)

1. **Save** (Ctrl+S) saves all the settings on the page.

- **Shop profile:** the shop name, phone and address printed at the top of receipts, an optional extra header line (for
  example a tax number) and the receipt footer.
- **Billing:** the shop type, a prefix for bill numbers, the currency and its symbol, and these switches: show batch and
  expiry fields in any shop, add tax to bills (using each product's tax %), allow billing when stock is zero, print a
  receipt after every sale, show the quick items under the bill, and **Round each bill to a whole amount** (23.50
  becomes 24). Rounding starts on for rupees and taka and off for currencies with cents such as dollars, euros and
  pounds; a shop that set up Salezy before 1.9.6 keeps rounding on until it changes it here.
- **Financial year starts:** the month your financial year begins. **Auto** uses April in India, July in Pakistan and
  January everywhere else. Analytics compares financial years from this month, and a bill series per financial year
  starts again on it.

### Tax invoices

Press **Ctrl+T** on the Settings screen to jump to the **Tax invoice** card. It is off until you turn it on, and bills
made before you turn it on keep printing exactly as they did.

1. Tick **Print bills as tax invoices**, and make sure **Enable tax on bills** in the Billing card is ticked too.
2. **Tax rules:** **Follow the currency** picks India with rupees ₹ and Pakistan with rupees Rs. Choose another if your
   shop needs it.
3. **Registration:** a registered shop prints a **Tax Invoice** (a **Sales Tax Invoice** in Pakistan). A composition
   dealer in India prints a **Bill of Supply** with the line "Composition taxable person, not eligible to collect tax
   on supplies", and charges no tax. A shop that is not registered prints a bill of supply without tax.
4. Type the **Shop tax number** (GSTIN, STRN or TRN), the **NTN** in Pakistan, and the **Legal name** if it is not the
   shop name. In India the **State code** is read from the first two digits of the GSTIN; type it only if it differs.
5. **Bill numbers:** keep **A new series every day**, or choose **One series per financial year** (April to March in
   India, July to June in Pakistan) for numbers like 2526-1 that never restart inside the year. Bills put on hold
   get their own HOLD- numbers, so holding and discarding a bill leaves no gap.
6. **PDF invoice page:** A5 (as before) or A4.
7. **Sale prices already include tax (MRP):** tick this when your prices are tax-inclusive. Salezy then takes the tax
   out of the price instead of adding it on top, and the receipt says **Tax included**.

What a tax invoice shows, on the receipt (58 or 80 mm, in any language) and on the PDF:

- The title, your legal name and tax numbers, and the customer's tax number when they have one.
- Each item's HSN code, but only when at least one item on the bill has a code.
- In India, CGST and SGST as separate lines, each half of the rate; IGST instead when the customer's state differs from
  yours, with the **Place of supply**.
- A **Tax summary** with the taxable value and the tax for each rate (5%, 12%, 18% and so on).

The tax shown on a bill is stored with the bill, so a reprint months later shows the same numbers even if a product's
tax rate or code has changed since.

## 40. Users and PINs

With no users, Salezy opens straight to the counter. Add at least one user with a PIN to require a login.

![Settings: users and PINs](images/settings-users.png)

1. The list of users, their role, and whether they have a PIN.
2. Click **Add user**.

![A new user](images/add-user.png)

1. Type the name.
2. Choose the **Role**: a **Cashier** can bill, see bills, take returns, reprint and handle customers; an **Admin** can do
   everything, including Settings, purchases, reports, expenses, closing the day, and editing or cancelling bills.
3. Type a PIN of 4 to 8 digits, and the same again to confirm.
4. Click **Save**.

**Edit / change PIN** changes a user, and **Deactivate** stops them logging in.

## 41. The receipt printer

![Settings: the receipt printer](images/settings-printer.png)

1. **Printer type:** **USB (ESC/POS)**, **Network (ESC/POS, port 9100)**, **Serial / COM (ESC/POS)**, **System printer
   (OS driver)**, or **No printer (preview only)**. Then type the printer's address in the box below; the hint under it
   says what to type.
2. **Preview sample receipt** shows a receipt on screen.
3. **Print test page** prints one.

Choose the paper width (58 or 80 mm) and the label size for barcode labels here too. Under **How to print the
receipt**, **Picture** (the usual choice) draws the receipt itself: a larger, clearer font, solid lines, long item names
wrapped beside their prices, and any language, Urdu and Hindi included. **Text** sends only the letters and the printer
uses its own small font; choose it only for a printer that prints pictures very slowly.

### A4 or A5 invoices instead of receipts

Shops that hand over a full-page bill (tiles, hardware, wholesale) can print one after every sale instead of the
thermal receipt. Set **After each sale, print** to **An A4 invoice on an office printer** (or A5) and choose the
**Office printer for invoices** (or leave it on the computer's default printer). The invoice has the shop's details,
the invoice number and date, a box for the customer with their phone and address, numbered and shaded rows (Sr#, item,
quantity, rate, discount, total), the gross total, discount and net total, the amount in words, signature lines and
"Page 1 of 2" when a long bill runs on. **Ctrl+P** reprints it, and **Save PDF** saves the same page. The choice is
kept on each computer, so the office PC can print invoices while the counter prints receipts.

On Windows, **System printer** works with any printer that has a Windows driver, including most thermal ones. **USB
(ESC/POS)** talks to the printer directly; Windows needs the WinUSB driver for that.

## 42. A payment QR on the receipt

Salezy can print a QR code at the bottom of the receipt that the customer scans with their own banking app to pay you.

![Settings: the payment QR](images/settings-qr.png)

1. Choose **Payment QR**: **No payment QR**, **Generate from a payment address** (choose the **Address type**, such as
   a UPI ID in India or a payment link from your bank, and type your address), or **Use an image of my existing QR**
   (then **Choose image…**).

**Print it** chooses when: **On every receipt**, **Only on unpaid and credit bills**, or **Never print it**. The code is
made on this computer: there is no internet, no fee and no confirmation, so check your bank app for the payment.

## 43. Phone scanner settings

![Settings: the phone as a barcode scanner](images/settings-phone.png)

1. Tick **Let a phone on this Wi-Fi scan for this till**. It then starts with Salezy.
2. Click **Show the pairing QR** to connect a phone (see [section 17](#17-use-a-phone-as-the-barcode-scanner)).

The port is 8765 unless you change it. Billing works the same whether this is on or off.

## 44. Light and dark, and languages

![Settings: theme and language](images/settings-appearance.png)

1. **Theme:** Light or Dark. **Ctrl+D** switches anywhere in the app, as does the moon button in the top bar.
2. **Language:** 23 languages. The app changes at once, without restarting, and the bill in progress is kept.

![The counter in the dark theme](images/dark.png)

1. The light/dark button in the top bar.

Urdu, Arabic, Persian, Pashto and Punjabi lay the whole app out right to left.

![The counter in Urdu, right to left](images/urdu.png)

Urdu text uses the Noto Nastaliq Urdu font if your computer has it, and the system's own font if not.

---

# Part 8. Help and upkeep

## 45. Updates

Salezy checks for a new version a few seconds after it starts, when the computer is online. You can turn that off in
**Settings**.

![Settings: updates](images/settings-updates.png)

1. **Check for updates automatically at startup** (on by default).
2. **Check for updates now** checks straight away.

When there is a new version, Salezy tells you and shows what is new:

![A new version is available](images/update.png)

1. **Download and install** downloads it, checks the file is complete, and installs it. On Windows, Windows asks for
   permission first; click **Yes**. Salezy closes, updates itself and opens again. On Linux, the new AppImage replaces
   the old one and starts.
2. **Later** carries on with the version you have. Salezy asks again at the next start.

Updates never touch your data. Nothing is installed without you clicking **Download and install**.

## 46. Your data and backups

Everything is kept in one file on the counter computer:

- **Windows:** `C:\Users\<your name>\AppData\Roaming\Salezy\salezy.db`
- **Linux:** `~/.local/share/Salezy/salezy.db`

Salezy takes a backup automatically once a day, when it starts. It keeps the last 30, plus one from each of the last 12
months.

![Settings: backup and restore](images/settings-backup.png)

1. **Backup now** takes one straight away.
2. **Restore from backup…** puts back a backup you choose. Salezy shows what is in it first (shop, date, bills and
   products) and asks you to confirm. The current data is replaced and Salezy closes; start it again afterwards.

Choose a **Backup folder** if you want backups somewhere other than the data folder. Set a **Second copy folder** on a
USB stick or a synced folder (Google Drive, OneDrive): every backup is copied there too, so a broken computer does not
take your records with it. The section shows when the last backup was taken, and warns if one failed.

**Clear products and sample data…** empties the product list so you can enter your own: every product with its
batches, expiry dates and stock, and the categories left empty. Tick **Also remove customers and suppliers who have no
bills and owe nothing** to clear the sample customers and suppliers too. A backup is taken first, so **Restore from
backup…** brings everything back. A product already on a bill is hidden rather than deleted, so your old bills stay as
they were.

### Several PCs in one shop

Two counters, or a counter and the office PC, can share one shop: the same products, stock, customers, dues and
bills on every PC. Sell 5 on one PC and every PC shows 5 fewer.

![Settings: several PCs](images/settings-cluster.png)

1. On the PC that stays on all day, open **Settings → Several PCs** and press **Make this the main PC**. It shows a
   6-digit code.
2. On each other PC, install Salezy (the same version), open **Settings → Several PCs**, press **Join a main PC…**,
   pick the main PC from the list (or type its address, shown under the code), type the code and a name such as
   "Front counter". That PC's own data is replaced by the shop's, and Salezy closes; start it again.

Every PC keeps a full copy and keeps selling when the Wi-Fi drops or the main PC is switched off. A small screen
icon in the top bar shows the state: green when the PC is in step, amber when it is working alone with changes
waiting (they go across by themselves when the PCs meet again), red when this PC needs updating to the main PC's
version.

- Stock and balances add up: PC 1 sold 5 and PC 2 sold 3 while apart, so every PC shows 8 fewer.
- Each PC numbers its own bills (counter 2's start with `2-`), so two PCs never give the same number.
- If the same old bill or payment was changed on two PCs while they were apart, the later change is kept, the
  earlier one is undone (its stock and money too), and it is listed under **Needs a look**. Check it and press
  **Mark as seen**.
- Each counter closes its own cash drawer in **Close the day**.
- If the main PC breaks, open **Several PCs** on another PC and press **Make this the main PC**; then use **Join
  another main PC…** with the new code on the others, including the old main PC when it comes back. Nothing a PC
  sold in the meantime is lost.

## 47. Keyboard shortcuts

**At the counter**

| Key | Does |
|---|---|
| F2 | New bill (from any screen) |
| F3 | Price check |
| F4 or Enter | Quantity of the selected line |
| F5 | Discount on the selected line |
| F6 | Choose the customer |
| F7 / F8 | Hold the bill / recall a held bill |
| F9 | Cash: take the exact amount and save |
| F10 | Card / Udhaar / Split: card, wallet, credit or part payment |
| F11 | Discount on the whole bill |
| + / − | One more / one less of the selected line |
| Del | Remove the selected line |
| Ctrl+Z | Undo |
| Ctrl+E | Change the price of the selected line |
| Ctrl+B | Choose the batch |
| Ctrl+G | Substitutes (same generic name) |
| Ctrl+R | Prescription details |
| Ctrl+N | Add the item that was not found as a new product |
| Ctrl+P | Reprint the last bill |
| Ctrl+Q | Show or hide quick items |
| Ctrl+Shift+N | Clear the bill |
| Ctrl+Shift+Q / Ctrl+Shift+C | Save as a quotation / as a delivery challan |
| Ctrl+Shift+W | Retail or wholesale prices |
| Ctrl+Shift+S | Phone as a barcode scanner |
| 3* then scan | Add three at once |

**On other screens**

| Key | Does |
|---|---|
| Ctrl+L / Ctrl+X / Ctrl+B | Customers: into the ledger / cancel a payment / adjust the balance |
| Ctrl+L | Purchases: the supplier's ledger, where a payment can be cancelled |
| Ctrl+T | Settings: jump to the tax invoice card |
| Ctrl+Shift+E | Reports: accountant export (Tally XML or CSV) |
| Ctrl+M / Ctrl+Y | Analytics: sales or profit / calendar or financial year |
| Ctrl+J / Ctrl+L | Analytics: the next period / the next list in the rankings |
| ← / → | Analytics: pick a month on the chart |
| Ctrl+E / Ctrl+P | Analytics: export to Excel or CSV / save a PDF summary |

**Anywhere**

| Key | Does |
|---|---|
| Ctrl+1 … Ctrl+9 | New bill, Bills, Quotes, Products, Customers, Purchases, Reports, Settings, Expenses |
| Ctrl+0 | Analytics |
| Ctrl+D | Light or dark |
| Ctrl+Shift+L | Switch user |
| Ctrl+Shift+D | Customer display |

Each screen lists its own shortcuts in the key strip at the bottom.

## 48. If something goes wrong

- **Windows says "Windows protected your PC" when installing.** Click **More info**, then **Run anyway** (see
  [section 2](#2-install-salezy)).
- **The scanner does nothing.** Click in the search box, then scan. A USB scanner types into whichever box has the
  cursor. Make sure it is set to press Enter after the number (most are).
- **"Only … in stock" when adding an item.** Stock would go below zero. Correct the stock (see
  [section 28](#28-correct-the-stock)), or turn on **Allow billing when stock is zero** in Settings.
- **Nothing prints.** Open Settings, check the printer type and address, and press **Print test page**. If USB does not
  work on Windows, try **System printer** with the printer's own driver.
- **Urdu or Hindi prints as question marks, or the print is small.** Set **How to print the receipt** to **Picture** (see
  [section 41](#41-the-receipt-printer)).
- **The phone cannot connect.** The phone must be on the same Wi-Fi as the counter. Open the address shown in the pairing
  window, accept the certificate warning, then type the six-digit code. If the camera does not open, the page must be
  the **https** address.
- **"Only an admin can open this screen".** Purchases, Reports, Settings and Expenses need an admin. Press
  **Ctrl+Shift+L** and log in as one.
- **The app closed in the middle of a bill.** Start it again: the bill in progress comes back by itself.
- **The computer broke.** Install Salezy on the new one, then use **Restore from backup…** with a backup from your second
  copy folder (see [section 46](#46-your-data-and-backups)).

## 49. Uninstalling

On Windows, open **Settings → Apps**, find **Salezy** and click **Uninstall**, or use **Uninstall Salezy** in the
Start menu. On Linux, delete the AppImage.

Uninstalling removes the app but keeps your data and backups, so reinstalling brings everything back. To remove the data
too, delete the Salezy data folder (see [section 46](#46-your-data-and-backups)) after making sure you have a backup you
want to keep.

## 50. Words you will see

| Word | Means |
|---|---|
| **Walk-in** | A customer who is not in your customer list. You can still put their name on the bill. |
| **Udhaar / credit** | Goods given now and paid for later; it adds to what the customer owes. |
| **Dues** | What a customer owes you. |
| **Payables** | What you owe your suppliers. |
| **Hold / recall** | Park a bill and pick it up again later. |
| **Batch** | One delivery of a medicine, with its own expiry date. |
| **FEFO** | First expiry, first out: the batch that expires first is sold first. |
| **MRP** | Maximum retail price: the price printed on the pack. |
| **Generic / salt name** | The medicine inside, such as paracetamol; used for search and substitutes. |
| **Scheduled / Rx** | A prescription-only medicine. |
| **Loose** | Selling part of a pack, such as single tablets from a strip. |
| **Quotation** | A price offered to a customer, without selling anything. |
| **Delivery challan** | A note for goods sent before the bill; the goods leave stock now. |
| **Day close / Z report** | The end-of-day count of the cash drawer, printed. |
| **Round off** | The small amount added or taken off so the total is a round figure. |
| **Wholesale price** | A lower price for trade customers. |
| **Variant** | One size and colour of a clothing style. |
| **ESC/POS** | The language most receipt printers understand. |
| **Admin / Cashier** | The two kinds of user: an admin can do everything, a cashier can bill. |
| **Tax invoice** | A bill that shows the shop's tax number and the tax on each rate, as the law asks of a registered shop. |
| **Bill of supply** | What a composition or unregistered shop in India gives instead of a tax invoice; it shows no tax. |
| **GSTIN / STRN / NTN** | Tax registration numbers: GST in India, sales tax and income tax in Pakistan. |
| **HSN / SAC** | The code for a kind of goods or service, printed on an Indian tax invoice. |
| **CGST / SGST / IGST** | India's GST split: central and state halves within a state, or one integrated tax between states. |
| **Taxable value** | The amount the tax is worked out on, after discounts and before tax. |
| **Tally** | The accounting software most accountants in India and Pakistan use; Salezy exports to it. |
| **Voucher** | One entry in the accounts: a sale, a purchase, a receipt or a payment. |
| **Credit note / debit note** | A return from a customer / a return to a supplier, as the accounts record it. |
| **Financial year (FY)** | The twelve months your accounts run over, such as April to March in India or July to June in Pakistan. |
| **Like for like** | Comparing the same stretch of days: 1 to 5 November against 1 to 5 October. |
| **Dead stock** | Goods on the shelf that did not sell at all in the period you chose. |

## 51. Get help

If you are stuck, write to [support@zylio.net](mailto:support@zylio.net) with what you were doing and a photo or screenshot
of the screen. The **About** line in Settings, under **Updates**, shows which version you have.

Salezy is free, and made by a small team at zylio. If something in this guide doesn't match your screen, tell us at
[support@zylio.net](mailto:support@zylio.net).
