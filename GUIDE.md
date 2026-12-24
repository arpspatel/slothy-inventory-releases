# InventoryApp: user guide

How to use the app, page by page. For a start-to-finish walkthrough of recording buys and sells, see
[how the workflow works](WORKFLOW.md). To install the app, see the [README](README.md).

- [Quick start: optional accounts](#quick-start)
- [Getting started](#getting-started)
- [The basics: quantities come from trades](#the-basics-quantities-come-from-trades)
- [Dashboard](#dashboard)
- [Inventory](#inventory)
- [Buying and selling](#buying-and-selling)
- [Pending Trades](#pending-trades)
- [Trade History](#trade-history)
- [Package tracking](#package-tracking)
- [Selling: what's available](#selling-whats-available)
- [Consignments](#consignments)
- [Counterparties](#counterparties)
- [Expenses and shipping labels](#expenses-and-shipping-labels)
- [Reports](#reports)
- [AI features](#ai-features)
- [Settings, backups and your data](#settings-backups-and-your-data)
- [Importing your spreadsheet](#importing-your-spreadsheet)
- [Shortcuts](#shortcuts)

## Quick start

The app works on its own: you can import or type in your inventory and record buys and sells without signing up for
anything. These three free or low-cost accounts are **optional**. Each one adds a feature, and together they bring out
the app's full potential. Set up the ones you want, in any order. Each key or token goes into **Settings →
Integrations**, where it's stored encrypted on your PC.

| Step | Service | What it adds | Cost |
|---|---|---|---|
| 1 | Google Gemini (AI) | Import a spreadsheet in any layout; identify items from photos or their name | Free |
| 2 | Shippo | Buy shipping labels inside the app | Free account; you pay the postage |
| 3 | Parcel (ParcelApp) | Track packages coming to you, and labels bought elsewhere | Premium, $4.99 a year |

### Step 1: a free Gemini AI key (recommended)

**Recommended before your first import.** With a Gemini key, **File → Import any spreadsheet with AI…** reads your
spreadsheet as it is and works out which column is which. You don't have to convert it to a set format first.

1. Go to [aistudio.google.com/apikey](https://aistudio.google.com/apikey) and sign in with your Gmail (any Google
   account).
2. Accept the terms if asked, then click **Create API key**. Copy the key.
3. In the app, open **Settings → Integrations → Gemini (AI)…**, paste the key and click **Save key**.

**Cost:** free. The free tier has daily limits that are far more than an import needs. Settings
shows this month's usage. A Gemini app or Google AI Pro subscription doesn't include an API key; you need this one.
On the free tier, Google may use what it's sent to improve its products. For an import that's only the first 25 rows
of each sheet. Identifying items (from photos or with Get info) searches the web, which needs billing turned on in AI Studio; see
[AI features](#ai-features).

### Step 2: a free Shippo account for shipping labels

With a Shippo API token, **🏷 Create label…** on Pending Trades compares carrier rates, buys the label, saves it and
puts the tracking number on the trade. Labels bought this way are tracked automatically.

1. Sign up at [goshippo.com](https://goshippo.com) on the free **Starter** plan.
2. In your Shippo account settings, add a payment method for postage.
3. Open [apps.goshippo.com/settings/api](https://apps.goshippo.com/settings/api) and generate an API token. A
   **live** token (`shippo_live_…`) buys real labels. A **test** token (`shippo_test_…`) makes free sample labels,
   which is handy for trying the app out.
4. In the app, open **Settings → Integrations → Shipping labels…**, paste the token, click **Save key**, then fill in
   **Ship-from address…** (it needs a phone number and an email).

**Cost:** the account is free. You pay the postage for each label you buy, usually at discounted rates. Shippo may
also charge a small fee per label above a monthly number; see [goshippo.com/pricing](https://goshippo.com/pricing) for
current fees. More in [Buying shipping labels](#buying-shipping-labels).

### Step 3: a Parcel subscription for tracking

**Parcel** tracks the packages coming to you (your buys) and any labels you didn't buy in the app. The app adds your
tracking numbers to Parcel and reads back their status, so you can follow them in Parcel on your iPhone, iPad or Mac
too.

1. Install Parcel from [parcelapp.net](https://parcelapp.net) (App Store) and subscribe to **Premium** in the app.
   The API needs Premium.
2. Sign in at [web.parcelapp.net](https://web.parcelapp.net) and generate an **API key**.
3. In the app, open **Settings → Integrations → Tracking…**, choose **ParcelApp** as the service, paste the key and
   click **Save key**.

**Cost:** Parcel Premium is **$4.99 a year** (the price can vary by country). Parcel allows 20 new tracking numbers a
day and 20 status checks an hour. The app counts its calls and stays under these limits. See
[Package tracking](#package-tracking).

## Getting started

The first time you open the app it creates an empty database in `Documents\InventoryApp\inventory.db` and offers to
import your spreadsheet (see [Importing your spreadsheet](#importing-your-spreadsheet)). You can also start empty and
add items and trades by hand.

The pages are in the sidebar on the left. The sidebar also has **Quick actions** (new item, new buy, new sell) and the
latest **spot prices**.

## The basics: quantities come from trades

You never type how many of something you have. The app works it out from your trades:

- A **buy** adds to what you have, and a **sell** takes away, but only once the trade is marked
  **✔ Trade Completed**. You always mark that yourself.
- While a trade is still open, a buy shows as **Incoming** and a sell as **Sell pending**. An item on an open sell is
  still on hand, but no longer *Available*.
- Cost is the **weighted average** of what you paid. Shipping and fees on a trade count as expenses, not as part of an
  item's cost.

## Dashboard

![The Dashboard](images/dashboard.png)

*The Dashboard (practice data): value cards across the top, holdings by metal, and the trades that need you under Needs attention.*

- **Action row:** ⟳ Live prices, ⟳ Sync tracking and Reports, with spot price and tracking
  status on the right.
- **Cards:** units, cost basis, melt value, melt − cost, total sold, realized P/L, expenses, net P/L this year and this
  month, buys pending (value on the way), sells pending (value and estimated profit) and listed for sale (value and
  profit at your asking price). **Cash** appears once the book has money in / out entries (see
  [Separate books](#separate-books-a-partners-money-a-personal-collection)); click it to open them.
- **Holdings by metal and type:** one row per metal with items on hand, items incoming (on open buys), weight, cost,
  average cost per ounce and melt (Goldbacks: value at the Goldback rate).
  ▸ opens its types.
- **Needs attention:** open trades that are waiting on a step from you. An [Open Box](#buying-and-selling) trade
  isn't listed just for waiting to ship; the trade cards count it as *open box*.

## Inventory

Every item has a metal, name, mint, weight, grade and, optionally, a serial number, type and picture.


![The Inventory page](images/inventory.png)

*Inventory: yellow rows have open trades. *On hand* shows how many are still available in brackets when some are promised on an open sell, e.g. 13 (7 avail.).*

### Weights and ounces

Enter the **Weight** as a number (fractions like `1/10` are fine) and pick the **Unit**: `oz`, `g`, `kg` or `lb`. The
app converts everything to ounces as you type:

| Metal | "oz" means | Shown as |
|---|---|---|
| Gold, silver, platinum, palladium | troy ounce (31.1035 g) | `ozt` |
| Copper | regular (avoirdupois) ounce (28.3495 g) | `oz avdp` |
| Goldback | counted in Goldbacks: unit `GB`, the note's denomination | `GB` |

So a 1 kg silver bar is 32.15 ozt, and a 1 kg copper bar is 35.27 oz avdp. Melt value uses the matching spot price.

**Goldbacks** are a metal of their own, not gold, so their price above the gold in them doesn't raise your gold
average. Pick metal **Goldback** and the unit switches to **GB**; enter the note's denomination as the weight (a 5
Goldback is 5 GB). Their value is goldback.com's daily exchange rate (US$ per Goldback, set at 10 AM MST), fetched
with the spot prices at most once an hour; you can also type it in Settings → *Spot prices…*.

### Products and serials

Every serialised bar or coin is its own item, with its own cost, listing and history. Items with a serial that share
metal, name, mint, weight and grade count as one **product**.

- **On Inventory**, a product shows as one bold row with totals. ▸ opens it to list each serial.
- **Buying more:** select the product and click **Buy more…**, then type or paste the new serials, one per line or
  separated by commas. The quantity follows the number of serials.
- **Selling:** select serial rows (Ctrl- or Shift-click for several) and click **Sell selected…**. Or select the
  product row and pick its serials from a list.
- **Editing:** Edit on a product row changes all its serials. Edit on one serial changes just that one, unless you tick
  *apply to all*.
- **Serials you find out later:** buy the item without serials (for example, quantity 2), then **Edit** it and type its
  serials, comma-separated, in *Cert / serial no*. It becomes one item per serial, grouped as a product, and the cost
  doesn't change. If some are still on the way, type just the ones you have; add the rest when they arrive.
- **Serial ranges:** `1984-2000` means all 17 serials from 1984 to 2000. `P0098-P0102` (or `P0098-0102`) keeps the
  prefix and leading zeros. Mix ranges and single serials with commas. If a prefix itself ends in a dash, repeat it:
  `PAMP-1234-PAMP-1240`.

### Item types, pictures and cost

- **Type:** Vintage, Modern, Art, Generic or Sovereign, or type your own. Set it in **Edit**. Inventory can filter
  by type (*Not set* finds items without one). It doesn't affect prices or P/L.
- **Weight filter:** Inventory's *Weight* list shows the weights your items have, lightest first (1 g, 1/10 oz,
  1 oz, 10 oz, 1 kg…). Pick one to see only those items; with a metal chosen it lists only that metal's weights.
- **Picture:** paste a web link to the item's photo into *Picture URL* in **Edit**, or pick a stock picture in
  **✨ Get info**. **Picture** on Inventory opens it. Serials of a product share one picture, and a serial can have
  its own instead.
- **Photos:** **📷 Photos & identify** keeps a front, a back and other photos of an item on this PC, and can identify
  it from them; see [AI features](#ai-features).
- **Preview:** the panel on the right of Inventory shows the selected item's photo (front first; click a thumbnail
  under it for the back or other photos, double-click to open it full size) and its details: mint, variety,
  mintage, cert, serial, ask price and reference, with clickable links. The **📷** column marks items that have
  photos; click its heading to sort them together. **Hide ▸** gives the table the full width again; **◂** brings
  the panel back.
- **Get info:** in the new-item window or **Edit**, type the name and click **✨ Get info** to look up the mint,
  variety, mintage and reference entry from the name alone, and to pick a stock picture of it; see
  [AI features](#ai-features).
- **Cost:** an item bought in the app gets its cost from its buys. To change it, change the buy. An item imported from
  your spreadsheet without a cost can be given one in **Edit** (*Cost / unit*).
- **Deleting:** Delete removes an item, but only if it isn't on any trade other than its import. Otherwise the message
  lists the trades it's on.
- **Mint** is a list of the mints your items already use; type to filter it, or type a new one. A name that matches
  one in use (apart from capitals and spaces) takes that spelling. **Trade → Mints…** lists them with how many items
  each has: rename one, or rename it to another's name to merge the two.

### Combining items that are the same thing

When the same thing ended up as several items (for example generic rounds bought at different times), select them on
Inventory and click **Combine…**, then pick the one to keep. Their trades, returns, photos and asking prices move
to it, the others are deleted, and their cost pools into one average. The window shows realized P/L before and after,
and a backup is made first. *Show → All items* finds sold-out ones too. Serialised pieces, or items of different metals
or weights, can't be combined.

## Buying and selling

Start a trade from the **Trade** menu, the Quick actions or the buttons on each page. Pick existing items (or
*New item…* on a buy), set the quantity and the unit price, and choose the counterparty.


![A sell in the trade window](images/sell-dialog.png)

*A sell in the trade window: the trade's details at the top, its items below. Inventory only changes once the status is Trade Completed.*

| Step | Buy | Sell |
|---|---|---|
| 1. Create | pick items, set qty and unit price | pick items, set qty and sell price |
| 2. Starting status | **Ship First/Trade** or **Payment Completed** (default) | **Awaiting Payment** (default), then **$ Payment Completed** |
| 3. Tracking added | status becomes **Trade Pending**; the next tracking sync adds it to TrackingApp | same |
| 4. In transit | a tracking sync updates the status and expected date | same |
| 5. Delivered | sync sets **Delivered** (the row turns green); check the item | sync sets **Delivered**; confirm with the buyer |
| 6. Complete | **✔ Trade Completed** (never automatic) | same |
| 7. Result | moves to **Trade History**; on hand and average cost updated | moves to **Trade History**; on hand reduced, sale and P/L recorded |
| Lost in the mail | **Lost/No Refund**: nothing added, cost written off as a loss | **Lost/No Refund**: items leave inventory, booked as a sale |

- **Changing items on a trade:** open it, select a line and click **Remove selected line** (or press Delete), then pick
  another item and **Add line**. Double-click a Qty or Unit $ cell to change just that. **Save** applies the changes;
  **Cancel** leaves the trade as it was.
- **Payment method and detail:** pick Zelle, Venmo, PPFF, Cash App, Credit Card or Cash, or type another. The detail is
  the username, phone or email. For a card, enter only the last 4 digits; the app refuses a full card number.
- **Paid or not:** **Paid?** on the trade follows the status at first and then stays as you set it, so adding tracking
  to an unpaid trade doesn't make it look paid. An unpaid trade shows **· unpaid** and appears under *Needs attention*.
  **$ Payment Completed** (Pending Trades) or *Mark paid* (Trade History) clears it.
- **Open Box (ship later):** when a buyer pays for items now and wants them shipped later together with more, set
  **Ship method** to **Open Box**. Keep the one trade open and add their next items to it. Until it has a tracking
  number, the Dashboard counts it as *open box* and doesn't remind you to ship it or how long it has been open. When
  the box ships, pick the carrier as the ship method and add the tracking number (buying the label in the app sets
  the carrier for you); from then on it's a normal trade.
- **Counterparty box:** start typing to pick someone you've traded with. Their type and address are filled in. A new
  name is saved as a counterparty with the trade.

## Pending Trades

Your open trades. Right-click a trade (or use **More ▾**) for the less common actions.


![The Pending Trades page](images/pending-trades.png)

*Pending Trades: green rows are delivered and waiting for you to check the package and click ✔ Trade Completed.*

- **Partly delivered…:** when only part of a trade arrives (or ships), enter how many of each line arrived. That part
  is completed on the original trade, and the rest moves to a new open trade with the same details. Add the second
  tracking number to the new trade when it ships.
- **Set post / order link… (selected trades):** select the trades (Ctrl/Shift-click for several), paste one Reddit
  post, order page or other link, and it goes on all of them, for example a lot bought from one post or one order
  that ships in parts. Blank clears it. *Open post / order link* opens the selected trade's link.
- **Lost/No Refund**, **Cancel trade** and **Delete…** end or remove a trade.

![Post / order links for several trades](images/links-dialog.png)

*One link for the selected trades: paste it once and Save (practice data).*

### Packing slips (4x6 labels)

**🖨 Packing slips** lists the open sells that haven't been delivered yet, with the ones you had selected already
ticked. **Print selected** opens the same print window as labels, with a preview of each 4x6 page:

- Each sell is a framed slip: the **username** and trade number on a black band, then the buyer's name, the shipping
  method and the **tracking** number (in blocks of four, easy to check against the label; a line for each box when
  there are several). Then one line per item, with a box to tick as you pack it, the quantity in bold and the weight
  and name, grade and serial. The bottom corner counts the lines and pieces. No prices are printed.
- If you bought the label in the app, the slip also shows **Box**: the box and weight you bought it for
  (e.g. *10x8x4 in · 1 lb 4 oz* or *Small Flat Rate Box · 6 oz*), so you know what to pack it in; labels bought
  before this version get theirs filled in at the next tracking sync. The list has a
  *Box* column too.
- As many slips as fit go on each label, with a dashed ✂ cut line and a little space between them. A slip that
  doesn't fit what's left of a label starts a new one; only a slip too long for a whole label carries on onto the next.
- Pick your label printer and click **Print**. The printer and its settings (paper 4x6) are the same ones remembered
  for labels; **Open PDF** prints from your PDF viewer instead.


![Choosing sells to print](images/packing-slips-dialog.png)

*Pick the sells to pack. The ones you had selected in Pending Trades are already chosen.*

![A 4x6 packing slip label](images/packing-slip-label.png)

*Three sells on one 4x6 label: username and trade number, shipping method, tracking (or *not yet*), then the items to tick off, with a ✂ cut line between slips.*

### Buying shipping labels

Select an open sell and click **🏷 Create label…** to buy its shipping label without leaving the app. You need an
account with a label service and its API token in Settings → Integrations → *Shipping labels*, plus your ship-from address.

1. **Ship to** is filled in from the trade's address (or the counterparty's). Check it and fix anything missing.
2. **Package:** pick a flat-rate envelope or box, or *Custom box* and type its size. Enter the weight in pounds and
   ounces: box, packing and metal together. Tick *Signature confirmation* if you want it. The app remembers your last
   package.
3. **Get rates** first checks the address with the carriers. If they'd write it differently (a ZIP+4, a
   standard street name) or can't find it, a window shows what you typed next to their version, with the changes
   marked; choose *Use the carriers' version* or *Keep mine*. Then it shows every carrier and service on your
   account, cheapest first. **Check address** under Ship to runs the same check whenever you like; the line beside it
   says whether the address checked out and whether it's residential. Edit the address afterwards and it's checked
   again before the next rates.

   ![The address check](images/address-check.png)

   *The carriers' version next to yours, with the changes marked (fictional address).*

4. Pick one and click **Buy label**. After you confirm, the label is bought and saved as a 4x6 PDF (nothing prints
   yet). The trade gets the tracking number and carrier, moves to **Trade Pending**, and the label's cost goes into Shipping
   labels on that trade, so it counts in your shipping P/L straight away.

![Create label for one trade](images/create-label.png)

*One trade: the address checked and corrected, a flat-rate box, and the rates cheapest first (practice data, test
token).*

**Several labels at once:** select several sells (Ctrl/Shift-click) and click **🏷 Create label…**. One window
lists them all, and each address is checked with the carriers and priced straight away.

![Labels for several trades](images/bulk-labels.png)

*Four trades: one corrected (selected, with what was typed beneath), one as typed, one the carriers couldn't verify
and one missing its street (practice data, fictional addresses).*

- **Ship to / Address:** the address that goes on each label. Where the carriers would write it differently, their
  version is used (✓ corrected). Select the row to see what you typed next to theirs, then click *Use mine* or *Use
  the carriers' version*. An address they couldn't verify (⚠) waits until you click *Keep this address* or fix it
  with **Edit…**. An address with something missing waits for **Edit…** too.
- **Package:** set the box and weight, then click **Apply to all**, or select some rows and click **Apply to
  selected**. The new package is priced again automatically.
- **Service for all:** *Cheapest for each*, or a service such as Ground Advantage. A trade that doesn't offer it
  gets its cheapest, and the status says so.
- **Edit…** (or double-click a row) opens that trade in the one-label window: change its address, package or rate,
  then click *Use this*. **Leave out** skips a trade.
- **Buy N labels · $total** lists every label and the total before buying. Labels are bought one at a time. If one
  fails, the rest stop so nothing is bought twice. Fix that one, click **Get rates** and buy the rest. Afterwards
  the window offers to print them all at once.

- Labels you buy this way are tracked through the label service, not your tracking service, and
  **⟳ Sync tracking** updates them too. They're never added to your tracking service, so they don't use its daily adds.
- **🖨 Print labels:** select one or more trades on Pending Trades (Ctrl/Shift-click to choose several) and click
  **🖨 Print labels**. Their labels are put together, one per page, and the app's print window opens:
  - a preview of each label (◀ ▶ to page through);
  - **Printer**, and **Printer settings…** for that printer's own options (paper size, darkness, speed). Set the paper
    to 4x6 once; the app remembers the settings for each printer, and the printer you used last;
  - **Copies**, **All** labels or **This one**, **Fit to the paper**, and **Sharp black and white** (on for thermal
    printers: each label is drawn at the printer's own resolution with crisp edges, so barcodes scan cleanly);
  - **Open PDF** prints from your PDF viewer instead.

  Trades with no label bought in the app are named so you know which ones are missing.
- **Send the buyer the tracking link:** buying a label copies the carrier's tracking link, ready to paste into your
  message. To copy it again, select the trades → *More ▾* (or right-click) → **📋 Copy tracking link** (several trades
  give one line each, with the trade number); in the several-labels window, select bought rows → **📋 Copy tracking
  link**.
- **Copy the label as a picture:** select the trades → *More ▾* (or right-click) → **📋 Copy label as a picture**, then
  paste it into a chat or email (several labels come out side by side). In the several-labels window: select bought
  rows → **📋 Copy label (picture)**. The label shows your return address, so only send it where that's fine.
- **Refund a label to redo it:** select the trades on Pending Trades → *More ▾* → **↩ Refund label…**. It lists
  each label and the total before asking. If a trade has more than one label (say you bought a second one for a
  different box), you tick which to refund instead: the replaced one is ticked and the trade's own tracking number
  isn't, so refunding just the replaced one leaves the trade as it is. Otherwise the trades lose the tracking number and go back to waiting to ship, and
  the app offers to make new labels for them right away. In the several-labels window, select bought rows and click
  **↩ Refund label**: they go back in the list, priced again, ready to buy. Only refund labels you haven't shipped
  with. A refund the label service refuses (e.g. a label already scanned) leaves that label on its trade and says
  why. USPS refunds can take a couple of weeks to reach your account.
- **Expenses → Shipping labels…:** *Print labels* does the same for the bought labels you select there. *Open label* opens one. *Void label…* asks for a
  refund of a label you didn't use; the trade loses the tracking number and goes back to waiting to ship.
- With a **test token** the labels are samples and nothing is charged. The dialog says TEST MODE.
- The label service gets the buyer's name and address, because they're printed on the label. Nothing else leaves the
  app: no items, prices, notes or usernames.
- Saved labels are in `Documents\InventoryApp\labels`.

## Trade History

Finished trades. A From / To date range applies to both views:


![Trade History by trade](images/trade-history.png)

**By trade*: one row per trade with its cost, P/L and shipping result. Red rows lost money (here, a lost buy). **?** in Ship +/− means the label cost hasn't been uploaded yet.*

![Trade History by item sold](images/trade-history-by-item.png)

**By item sold*: one row per item sold, so you can sort every sale by item, margin or buyer.*

- **By trade:** one row per trade, buys and cancelled trades included. ▸ opens a trade's items, each with its own
  price, cost and P/L. Search also finds items and serials inside a trade.
- **By item sold:** one row per item sold, with qty, unit price, sale price, cost, P/L, margin and buyer, so you can
  sort every sale across trades.

A trade or item that lost money is red. The footer totals what's on screen; with no filter it also subtracts the
expenses for the date range to give net P/L.

- **Reopen** sends a trade back to Pending Trades and undoes its effect on inventory. Finishing it again asks whether
  to keep its original completed date.
- **Return / refund…** records what happened after a trade finished, on its own date, so the original month stays as
  it was. A trade with one shows **↩**. Remove the return before reopening the trade or changing its items.

| What happened | Enter | Effect |
|---|---|---|
| Buyer returned units | units and the refund | units back on hand at their cost; the sale is reversed |
| Partial refund, buyer kept the item | refund only | sale price goes down |
| You sent units back to the seller | units and the refund | units leave at average cost; any difference is a gain or loss |
| Seller refunded part, you kept the item | refund only | lowers the cost of what's on hand |
| Money back on a lost buy | money back | reduces the amount written off |
| Lost sell: you refunded the buyer | refund | reverses the sale |
| Insurance paid out | amount received | income against what was written off |

## Package tracking

The app adds your tracking numbers to a package-tracking service and reads back their delivery status, so you
can follow packages in that service's own app on your phone too. Pick the service in Settings → Integrations → *Tracking*
→ *Service* (the list shows the ones the app works with) and paste its API key underneath.

- The app syncs once when it opens and whenever you click **⟳ Sync tracking** (Dashboard, or *More ▾* on
  Pending Trades). To sync on its own as well, set
  Settings → Integrations → *Tracking* → *Sync tracking* to **Every hour** or **Every 2 hours** (off by default).
- Each service limits how many numbers you can add a day and how often you can sync. The app counts its own calls
  and won't make one that would go over, so an add is never wasted. Settings shows how many you've used.
- Saving a tracking number sets the trade to **Trade Pending**. The next sync adds it to the service by itself,
  then reads its status. To add straight away, click **⟳ Sync tracking**.
- **An order in several boxes:** put every tracking number in the trade's *Tracking #*, with commas between them.
  Each box is added and followed on its own, and the trade becomes **Delivered** only when every box has arrived.
  Pending Trades shows how many have arrived (*1 of 2 boxes delivered*), the trade window lists each box, and
  **Track (carrier's page)** opens a page for each. Adding a second number later doesn't add the first one again.
- A sync marks as added any number the service already has, so numbers you added in the service's app yourself
  don't need adding again.
- **Clearing out finished packages:** after **⟳ Sync tracking**, the app lists the packages the service still
  has whose trades are all finished in the app (completed, lost or cancelled), and copies their tracking numbers
  to the clipboard so you can find and remove them in the service's app. A package shared with a trade that's
  still open isn't listed. Automatic syncs only mention the count in the status bar.
- A failed add (for example, a mistyped number) isn't retried by itself, so it doesn't use up an add on every
  timed sync; it shows under *Needs attention*. Fix the number (the next sync adds it), or click **⟳ Sync tracking**
  to try it again.
- On Pending Trades, *More ▾* also has **Track (carrier's page)**, which opens the carrier's tracking page for the
  selected trade.
- The carrier comes from the shipping method: UPS, FedEx, otherwise USPS.
- Labels bought in the app ([Buying shipping labels](#buying-shipping-labels)) are tracked through the label service
  instead, in the same sync.
- **Only the bare minimum leaves the app:** the tracking number, the carrier and a short delivery name. Never the
  counterparty, address, items or prices, whichever service you use.
- **Delivery names:** a delivery is named only with a short label for buys or sells and the trade number, so the
  service never holds what's in a package or who it's for. Set your own labels in Settings → Integrations → *Tracking* →
  *Delivery names*: something you'll recognise in the tracking app on your phone (an arrow or a symbol works well),
  not a word like Buy, Sell or Gold. Leave them blank for just the trade number. The number matches the trade in
  Pending Trades.

### Where a package is

Click a trade in **Pending Trades** and a map opens under the list showing where its package is:

- **From** where it started (your ship-from address for a sell, the trade's address for a buy) and **To** where
  it's going, with the destination state shaded.
- **Now** where its last tracking scan was. A **thin pale line** is the part already travelled; a **bold line with
  an arrow** is the part still to go. Orange = a sell, purple = a buy coming to you, red-orange = a problem (an
  exception, a failed attempt, or no updates), green = delivered.
- Not scanned yet, or no tracking number yet: the line runs from where it starts to where it's going.
- **Several boxes:** each box has its own marker and line (*Box 1*, *Box 2*), and the details list where each one is.
- **Last known location:** when a scan has no place (for example *In transit to next facility*), the package stays
  where it was last scanned.
- The details are on the right: status, from, now (with the time of the last scan), to and the latest event.
  **Track (carrier's page)** opens the carrier's tracking page; double-click the map to open the trade.
- **Hide ▾** folds the map away to one line under the list, and the app remembers; **Show ▴** brings it back.
- It updates with every tracking sync. The map, cities and ZIP codes are built into the app (US Census data), so
  nothing is looked up online and no address leaves your PC.

![Pending Trades with a trade's map](images/pending-map.png)
*A sell picked in Pending Trades: travelled so far in pale, still to go with an arrow (practice data, made-up
addresses).*

## Selling: what's available

Everything on hand that you aren't keeping is for sale; there's no separate listing step. On **Inventory**, set **Show**
to **Available for sale** to list only items with something left to sell. The **Available** column is on hand − sell
pending − keeping. Example: 2 bars on hand, 1 kept and 1 on an open sell leaves 0, so the item isn't listed.

- **Avg cost/oz** is the average cost divided by the item's weight, in the same ounce as spot, so you can price
  against spot. A product row divides its total cost by its total ounces.
- **Ask price…** sets the asking price per unit. Select several to give them all one price.
- **Keep…** marks items or units as not for sale; they stay in your inventory but aren't available.
- **Sell selected…** with several items selected starts one sell, with their available quantities and asking prices
  filled in. Double-click a Qty or Unit $ cell to change it. **Lot price…** splits one agreed total across the lines in
  proportion to their value. Anything you don't sell stays available.

## Consignments

Consignments are **off** unless you turn them on: **Settings → Consignments… → Use consignments in this book**. While
they're off, the Consignments page, the *Consigned* view on Inventory and the *Owed to consignors* card are hidden.
Turning them on asks first, because once they're on you can turn them off only when no consigned items are here or
on an open sell and nothing is owed to a consignor; if something is still open, the app lists it. Shared books don't
use consignments.

Items someone gives you to sell for a fee. They're sold with ordinary sells, but they're never part of your own units,
cost, melt or holdings, and the profit on each sale is only your fee.

- **＋ Take in items…:** who they're from, their fee % (remembered for that person) and the items, each with its own
  fee if it differs.
- **Selling:** sell them like anything else. Each sale keeps the fee % it was sold at; the rest is what you owe the
  consignor. A refund takes back their share and your fee in proportion.
- The page lists each consignor with items received, still here, on open sales and sold, sales, your fees, paid out
  and **still owed**. The Dashboard shows what you owe consignors in total.
- **Pay out…** records money you paid them (it comes off Cash). **Give back unsold…** returns items you didn't sell.
  **Statement…** opens a page for them with their items, sales, fees and payouts, without buyer names.
- **Their fee %…** changes a consignor's fee for future sales.

## Counterparties

![The Counterparties page](images/counterparties.png)

*Counterparties, grouped by type with totals. ▸ opens a type to list everyone in it.*

Everyone you trade with, grouped by type: Reddit (P2P), eBay, Whatnot, Online (dealers), Coin Shop, Coin Show, and
Initial Import for sales imported from your spreadsheet. Each shows its address, number of trades, open trades,
amounts bought and sold, and last trade date.

- Everyone on a trade is added automatically, with the address from their latest trade.
- Common dealers (APMEX, BOLD, JM Bullion, Monument Metals, SD Bullion, Scottsdale Mint, Costco) are already
  listed. Delete any you don't use.
- Renaming a counterparty renames them on all their trades. Someone with trades can be renamed but not deleted.
- **Show trades**, **＋ Buy from** and **＋ Sell to** start from the selected counterparty.

## Expenses and shipping labels

![The Expenses page](images/expenses.png)

*Expenses: ⇄ rows come from trades and label files. Shipping collected from a buyer shows as a negative amount, because it offsets what you spent.*

The **Expenses** page records costs that aren't part of a trade: Shipping (mailers, postage), Materials (capsules,
flips), Fees and Other. Each expense can be linked to a trade.

- Shipping and fees typed on a trade show up here automatically as ⇄ rows. Don't enter them again by hand.
- They never change an item's cost or a sale's price, but they're included in P/L after expenses.

### Shipping labels

On a trade, **Shipping $** is what you paid on a buy and what you collected from the buyer on a sell (0 for free
shipping). What a label really cost comes from your label provider's export file:

| Trade | Shipping $ | Label cost | Shipping gain or cost |
|---|---|---|---|
| Buy | 12 paid | none | −$12 |
| Sell, buyer paid | 10 collected | 8 | +$2 |
| Sell, free shipping | 0 | 8 | −$8 |
| Sell, label not uploaded yet | 10 collected | waiting | +$10, marked **?** |

- **Expenses → Shipping labels… → Upload label file…** reads an `.xlsx` or `.csv` export with tracking numbers and
  costs. A Pirate Ship export works as it is. Upload the same or a newer file any time; your decisions are kept.
- Each label goes to the trade with the same tracking number. Refunded labels are never counted.
- A label that matches no trade isn't in your P/L until you choose: *Link to a trade…*, *Count as expense* or
  *Don't count*.
- Trade History's **Ship +/−** column shows the result per trade.

## Reports

Profit and loss month by month, for one year or all years (Ctrl+6).


![The Reports page](images/reports.png)

*Reports: the year's totals, net P/L per month (click a bar to break that month down), the monthly table and sales by metal.*

- **Cards:** sales, gross P/L, expenses, net P/L and money spent on buys.
- **Chart:** net P/L per month, green above zero and red below. Click a bar to break that month down.
- **Monthly table:** sales, cost of sales, lost buys written off, gross P/L and margin, each expense category, net
  P/L, buys and units sold. Net P/L = sales − cost of sales − lost buys − expenses.
- **Sales by:** a breakdown by metal, channel, counterparty or item, with P/L, margin and share of sales.
- **Export CSV…** saves the monthly table.

Sales count in the month they were completed, and open trades don't count until they're completed. Sales imported
from your spreadsheet have no date, so they show as **Undated** under All years.

## AI features

All of them use Google's Gemini and run only when you click their buttons. Create a free API key at
[aistudio.google.com/apikey](https://aistudio.google.com/apikey) and paste it into **Settings → Integrations → Gemini (AI)**. (A Gemini app or
Google AI Pro subscription doesn't include an API key.) Settings shows this month's usage.

- **Import any spreadsheet with AI** (File menu, into an empty database): Gemini reads the first 25 rows of each sheet
  and works out which column is which. You review and adjust the result, try it with **Preview**, then **Import**. The
  rest of your data is never sent to Google. On the free tier, Google may use what it's sent to improve its products,
  including any names or addresses in those 25 rows.
- **📷 Photos & identify** (Inventory, one item) or **New from photos…** (next to it):
  - **Photos:** add a **front** and a **back** with *Choose…* or *Paste* (a photo copied from your phone or a
    picture file copied in Explorer), plus any **other** photos. They're kept on this PC in the *photos* folder next
    to your database, turned upright and resized, with the phone's location and camera details removed. Your
    original file isn't changed. Double-click a photo to open it. The daily backup copies new photos to your extra
    backup folder.
  - **✨ Identify** sends the photos to Gemini. It reads the markings (maker, weight, fineness, serial, year) and
    searches the web for what the item is: its variety, its reference-guide entry (for example allengelhard.com
    for Engelhard bars), its **mintage** and how scarce it is, with links. Anything it can't read or find says
    **Not available**; it doesn't guess.
  - **Review:** each field shows your value next to the identified one. Click a row to tick or untick it. Empty
    fields start ticked; anything that would replace a value you entered starts unticked; `=` means they already
    match. **Apply ticked fields** saves them (tick *Apply to all serials* to update the whole product). From
    *New from photos*, **Create item…** opens the new-item window filled in with the ticked fields, and the photos
    join the item when you save it.
  - The result is saved, so opening the window again costs nothing. *Identify again* asks Gemini again.
  - Identifying searches the web, which needs a paid-tier key (turn on billing in AI Studio); the first 5,000
    searches a month are free.
- **✨ Get info** (in the new-item window, or **Edit** on an item): no photos needed. Type the name (the fuller the
  better: year, maker, weight, for example *1985 Engelhard 10 oz bar*) and click **✨ Get info**. Gemini searches
  the web for what you typed, plus any other fields you've filled in, and finds the mint, type, variety,
  mintage and reference-guide entry, with links.
  - The same review table shows what's on the form next to what was found. Tick the ones you want and click
    **Fill in ticked fields**: they go onto the form, and nothing is saved until you click **Save**.
  - When the name fits several varieties, Gemini lists them under *Markings* and leaves variety and mintage as
    **Not available** rather than guess. Add detail to the name (or use photos) and ask again.
  - **Stock pictures:** beside the answer, the app shows the product pictures from the pages Gemini found (no extra
    AI call: it just opens those pages). Click one for the **front** and another for the **back**; click a chosen
    one to switch it or clear it, and *Open its page* shows where the last one clicked came from. **Fill in** puts
    the front's link into *Picture URL*, and when you save they become the item's front and back photos, except
    where it already has a photo of your own (yours are never replaced). The Inventory preview and Photos &
    identify mark them as *stock pictures*; a photo of your own replaces one. Some sites don't allow downloads, and the links in an older
    answer stop working after a while: *Ask again* finds fresh pages, or copy a picture in your browser and
    **Paste** it in Photos & identify. Pictures belong to the sites they're from: for a listing, your own photos
    are safest.
  - The answer is saved: Get info with the same details shows it again for free. *Ask again* makes a new search.
- **Stock pictures for several items:** select them on Inventory (Ctrl+click or Shift+click; a product row counts
  once) and click **Stock pictures…**. **✨ Find pictures** goes through them one by one and shows each item's
  pictures. An item with a saved Get info answer needs no AI call; one without gets a Get info search first (one
  web search each, counted in your monthly limit). The first picture starts as the front of every item without a
  front photo of its own; change the choices the same way as in Get info, then **Save chosen pictures**. Items that
  already have their own front and back are skipped, a blank *Picture URL* gets the front's link, and **Stop**
  finishes the item being looked up and stops there.
- **Limits:** Settings → Integrations → Gemini (AI) has a monthly limit of web searches and of calls (300 each to
  start; 0 = no limit). Once one is used up the app refuses until next month, so a mistake can't run up a bill. It
  also has the *Reference sites* Identify prefers, and two models: the *research model* that reads the photos and
  searches, and a cheaper *fast model* for the rest.

## Separate books (a partner's money, a personal collection)

A *book* is one database file. Keep money that must stay apart, such as a partner's investment, in a book of its own:
its stock, average costs, profit and expenses never mix with your main one.

1. **Make the book:** **File → Switch book → Open / new book…**, type a name such as `Partner-Investment` and
   click Save. The app opens the new, empty book.
2. **Record the money put in:** **Trade → Money in / out…** → *Put in*, the amount and a note → **Add**.
   A **Cash** card then appears on that book's Dashboard.
3. **Trade as usual,** but only with that money. Record its buys, sells and expenses in that book, and keep the
   metal itself apart too (a labelled box), so a piece is never shipped against the wrong book's sale.
4. **Switch between books:** **File → Switch book** lists the books you've opened, or click the **BOOK** box at the
   top of the sidebar. The open book's name is shown there and in the title bar: check it before you save a trade.
5. **Split the profit:** that book's **Reports** and Dashboard show its realized P/L and expenses. A payout is
   **Money in / out… → Taken out**.

**Cash** is what the book's money should be: put in − taken out − buys paid + sales received − expenses, plus
refunds and insurance received (less refunds given). A trade counts once it's paid, and a cancelled one doesn't. The
app doesn't see your bank account, so compare it with the real balance now and then. A separate bank or PayPal
account for the book makes that easy.

**Moving pieces between books** (for example, splitting off a personal collection): on the **Inventory** page,
select the pieces (Ctrl/Shift-click for several) and click **Move to book…**. Pick the book (a new
`personal-collection` book is offered the first time), set how many units of each to move, and click **Move**.
They move at their average cost: this book shows a *Moved out* entry in Trade History with no sale and no profit or
loss, and the other book gets a *Moved in* buy at the same cost. No money moves, so cash, sales and profit stay as
they were, and the pieces' past trades stay in the book they were made in. Moving a piece back works the same way.

**Buying a piece for another book:** keep the buy in your main book, and in its trade window select the line and
click **On arrival →… → Move to personal-collection when completed**. The **Then to** column shows the mark. When
you complete the buy, the piece moves over at cost by itself, so all your trades stay in one book.

## Settings, backups and your data

Settings are in the **Settings** menu at the top of the window (or Ctrl+,). Each item opens the settings window on
its own tab, so you only see one area at a time:

| Settings menu | Tab | What's there |
|---|---|---|
| Integrations → Tracking… | Tracking | Tracking service, its key and usage, *Sync tracking*, *Delivery names* |
| Integrations → Shipping labels… | Shipping labels | Label service token, *Ship-from address…* |
| Integrations → Gemini (AI)… | Gemini (AI) | Gemini key, reference sites, research and fast models, monthly limits, this month's usage |
| Spot prices… | Spot prices | Manual prices, ⟳ Live prices, *Refresh live prices every … minutes* |
| Consignments… | Consignments | *Use consignments in this book* (off unless you turn it on) |
| Data & backups… | Data & backups | Database file, folders, *Move database…*, *Back up now…*, extra backup folder |

Closing the window keeps everything as saved; each part has its own **Save** button.

- **API keys** (tracking service, Gemini, label service) are stored encrypted so that only your Windows account on this PC can read them. The
  box is never pre-filled; paste a new key and click *Save key*, or *Remove key*.
- **Spot prices:** type prices by hand if live prices aren't available. *Refresh live prices every … minutes*
  fetches them on its own while the app is open: 5 minutes or more, or **Off** (the default: only when the app
  opens and on ⟳ Live prices). If the first lookup fails because the network isn't ready yet, it retries on its own.
- **TrackingApp:** pick the *Service*, paste its key, and set *Sync
  tracking* to **Off** (the default), **Every hour** or **Every 2 hours**, and your *Delivery names*.
- **Shipping labels:** paste your label service's API token, and set your *Ship-from address* (it needs a phone number
  and an email). See [Buying shipping labels](#buying-shipping-labels).
- **Automatic backups:** a copy of your database is saved in a `backups` folder next to it each day you open the app
  (last 30 kept), before anything is deleted (last 20) and before each update (last 10). *Open backups* shows them. To
  restore one, close the app and copy it over `inventory.db`, or use **File → Open / new database…**.
  Item photos are copied to `backups\photos` at the same time (new ones only; they're never removed, so a photo
  you replace is still there for an older backup).
- **Extra backup folder:** Settings → *Data & backups* → *Extra backup folder* → **Choose folder…** (for example a
  NAS share or a USB drive). Every automatic backup is then also copied there in two formats: the database
  (`.db`, to restore from) and an Excel workbook with the same name (`.xlsx`, the same sheets as **File → Export to
  Excel…**, to open anywhere). *Keep the last … days there*
  (7 by default) removes older ones from that folder so it doesn't fill up. Leave the folder blank to keep backups
  only next to the database. If the folder can't be reached, your normal backup is still
  made, the app tells you, and today's copy goes there the next time the app opens. **Clear** turns it off.
  The photos are copied there too, into a *photos* folder.
- **Data location:** shows where your database is, with *Open folder*, *Move database…*, *Open / new database…* and
  *Back up now…* (which also copies the photos into a *photos* folder next to the backup). The app remembers the location. If that folder is missing (for example, an unplugged drive), it
  warns you and opens the default one.
- **Errors:** an unexpected error shows a message and is saved to `error-log.txt` in `Documents\InventoryApp`.
- **Moving to a new PC:** copy `inventory.db` across. API keys can't be read on another PC or Windows account, so enter
  them again in Settings.

## Importing your spreadsheet

**File → Import from Excel workbook or CSV files…** imports a workbook laid out like the original Metals spreadsheet.
For any other layout, use **Import any spreadsheet with AI…** (see [AI features](#ai-features)).

- **Items** (and **Copper**): each item and what it cost, as an opening balance from *Initial Import*. When you know
  who you bought something from, edit that buy to set the counterparty and date. Cost and quantities stay the same.
- **Sold:** each row becomes a completed sale from *Initial Import* in Trade History. It counts in P/L but not in
  what's on hand. These sales have no date. You can move them to the right counterparty by editing them.
- **Pending Transactions:** imported as open trades with their details, but without items (the sheet doesn't say
  which ones). They show pink: open each, add its items, then complete it. If its items are already on the Items
  sheet, they're already counted, so don't add them again.
- **LivePrice:** spot prices.

**File → Export to Excel…** saves everything back out to a workbook.

## Shortcuts

| Keys | Does |
|---|---|
| Ctrl+1 … Ctrl+9 | Dashboard, Inventory, Pending Trades, Trade History, Reports, Consignments, (a shared book's page), Counterparties, Expenses |
| Ctrl+, | Settings |
| Ctrl+B | New buy |
| Ctrl+S | New sell |
| Ctrl+N | New item |
| Delete | Remove the selected line in a trade |

**Tables:** click a column heading to sort by it. Drag a column's edge to resize it; the width stays as you set it.

Updates: **Help → Check for updates…**. Your version: **Help → About**.
