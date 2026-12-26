# PDF Speed Reader

A desktop reader that displays one word at a time. Adjust the pace while reading, step back to a word you missed, or jump between pages without leaving full screen.

## Run locally

Use Python 3 with Tkinter installed. From the repository root, install the PDF library.

```sh
python -m pip install PyPDF2
```

Start the reader and choose a PDF in the file picker. Cancel to exit without opening a document.

```sh
python main.py
```

Choose a PDF with selectable text. The reader extracts text directly and does not perform OCR on scanned pages.

## Controls

| Goal | Buttons |
| --- | --- |
| Start or pause | Play, Pause |
| Adjust the pace | Speed Up, Slow Down |
| Review text | <<, >> for words and << Page, Page >> for pages |
| Improve readability | A+, A−, Change BG Color, Change Text Color |
| Change the window | Toggle Fullscreen, Exit |

The initial delay is half a second per word, about 120 words per minute.
