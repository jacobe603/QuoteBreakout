# Quote Breakout Calculator

A browser-based tool for distributing price adjustments proportionally across quote line items to hit a target total.

## Live Demo

[**Try it here**](https://jacobe603.github.io/QuoteBreakout/)

## Features

- **Excel Paste Support**: Copy columns A-O directly from Excel and paste into the tool
- **Smart Parsing**: Automatically extracts manufacturer, equipment, model, total net, markup, and bid price
- **Proportional Distribution**: Adjusts line item prices based on their relative markup contribution
- **Real-Time Summary**: Shows original total, target, new total, and adjustment amount
- **Editable Data**: Modify any field directly in the table
- **Add/Remove Rows**: Manually add line items or remove unwanted rows

## Usage

1. Copy line items from Excel (columns A through O, no headers)
2. Paste into the text area and click "Parse Data"
3. Enter your target total volume
4. Click "Calculate Breakout" to distribute the adjustment
5. Review the new volumes and markups for each line item

## How It Works

The calculator distributes the price adjustment proportionally based on each line item's markup amount:

- Items with higher markup receive a larger share of the adjustment
- Items with lower markup receive a smaller share
- The result always sums exactly to your target total

## Technical Details

- Single HTML file with embedded CSS and JavaScript
- No external dependencies or server required
- All calculations performed client-side
- Works offline once loaded
- Data stays in your browser (nothing sent to servers)

## Column Mapping

The tool expects data in the following column positions:
- Column B: Manufacturer
- Column C: Equipment
- Column D: Model
- Column L: Total Net
- Column M: Markup (MU)
- Column O: Bid Price

## License

MIT License
