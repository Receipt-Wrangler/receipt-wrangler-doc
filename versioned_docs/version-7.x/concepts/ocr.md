# Ocr

Ocr (Optical Character Recognition) is used in Receipt Wrangler to read the text from receipts. The text is then sent to
the configured AI, which turns it into a receipt.

## Tesseract

Tesseract is the OCR engine Receipt Wrangler uses.  
On a Ryzen 7 7840U (8 core/16 thread 5.1ghz boost) laptop, it takes about 2 seconds to process the image, and run OCR
from a scan from the mobile app.

Tesseract performs best with app screenshots, or photos with very little noise, and alignment(skew) issues.

## Better accuracy with vision

If Tesseract struggles with your receipts, use an AI model that supports vision, and check **Use Vision?** in
the [Receipt Processing Settings](/docs/concepts/system-settings/receipt-processing-settings). OCR is then skipped, and
the image is sent directly to the model.

## EasyOCR

:::info
EasyOCR was removed in v7.4.0. Receipt Processing Settings that used it are switched to Tesseract automatically when you
upgrade.
:::
