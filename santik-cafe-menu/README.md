# Santik Café: QR Menu & WhatsApp Ordering

This is one file, `index.html`. There is nothing to install and no build step.

## How customers use it
1. They scan the QR code on their table.
2. They tap items to add them. Drinks have Hot/Iced options, and the noodle section works in three steps: choose the noodle, then the flavour, then the protein.
3. They tap **View order** to check it, then enter their table number or name.
4. They tap **Send order on WhatsApp**. WhatsApp opens with the order already written, sent to 011-6068 9592.

## One QR code per table
Add `?meja=` and the table number to the link. That table number is filled in for the customer automatically:

```
https://YOUR-SITE/index.html?meja=5
```

Make each QR code with any free QR generator.

## Change prices or items
Open `index.html` and find `MENU DATA`. Each line looks like this:

```js
{ name: "Nasi Goreng Ayam", price: 10 },
{ name: "Teh O", options: HP(1.3, 1.5) },   // Hot, Iced
```

Edit the number and save. To change the WhatsApp number, edit `WHATSAPP_NUMBER` near the top of the script (use the 60 country code with no + or dashes).

## Put it online for free
- **Netlify Drop** (easiest): go to app.netlify.com/drop and drag in the `santik-cafe-menu` folder.
- **GitHub Pages**: turn on Pages for this repository and use the `santik-cafe-menu/` path.

## Prices to confirm
These came from the counter menu photo and look unusual:
- Laici, Limau, Limau Asam Boi and Lemon (the prices may be on the wrong row)
- Teh O Laici at 3.0/3.5
- Coffee: iced (4.0) is cheaper than hot (4.5)
