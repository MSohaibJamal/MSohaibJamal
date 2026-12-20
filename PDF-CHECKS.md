# A five-sheet PDF test for rotation and splitting

A document can have the right page count and still put the back of one form behind the front of a different one. Here is a small test you can run without using anyone’s real paperwork.

## Make the test file

Save this snippet as `packet.html`, open it in a browser and print to PDF. Use A4, portrait, 100% scale, and turn off browser headers and footers. The preview should have five sheets. The first form’s back is deliberately upside down.

~~~html
<!doctype html>
<html lang="en">
<meta charset="utf-8">
<title>Two forms and a cover</title>
<style>
  @page { size: A4 portrait; margin: 20mm }
  body { margin: 0; font: 22pt sans-serif; color: #182c49 }
  section { box-sizing: border-box; height: 230mm; padding: 10mm;
            border-top: 4pt solid #126354 }
  section + section { break-before: page }
  .inverted { transform: rotate(180deg) }
  small { display: block; margin-top: 40mm; font-size: 14pt }
</style>
<section>Cover<small>Two forms · A17 and B81</small></section>
<section>A17 · Front<small>Quantity 12</small></section>
<section class="inverted">A17 · Back<small>Check 12 pieces</small></section>
<section>B81 · Front<small>Quantity 21</small></section>
<section>B81 · Back<small>Check 21 pieces</small></section>
</html>
~~~

## Run the checks

I build FolioPress. These are the checks I use for its PDF tools. The same file works in other PDF editors.

1. Open the original in [Rotate PDF](https://www.getfoliopress.com/rotate-pdf). Set the range to **3**, choose **180°**, then save. Open the saved copy in a fresh viewer. The green rule should be at the top on every sheet. If all the other sheets flipped too, check whether you left the range blank.
2. Open that corrected copy in [Split PDF](https://www.getfoliopress.com/split-pdf). Choose **Separate cover, then every N pages** and enter **2**. In a splitter that accepts explicit groups, use **1,2-3,4-5** instead.
3. Unzip the result. Check the printed identifiers as well as the file sizes and page counts.

| Output | Original sheets | Expected contents |
| --- | --- | --- |
| 1 | 1 | Cover only |
| 2 | 2 and 3 | A17 front and back, both marked 12 |
| 3 | 4 and 5 | B81 front and back, both marked 21 |

## Check the failure case

Split the original every two pages **without** separating the cover. You still get three files. The first contains the cover and A17 front, the next pairs A17 back with B81 front, and the last contains B81 back alone. That is why file count alone is a poor test for a scanner workflow.

For a second test, remove the last section in the HTML and print again. The last PDF should now contain only B81 front. A missing back needs a rescan before distribution.
