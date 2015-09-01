# colgroup branch

[This changeset](https://github.com/renterup/jquery-datatables-rails/compare/94c8749...eceb6e8) allows you to specify a value for a "col-width" attribute on each &lt;th&gt; element. Then, the column widths will automatically adjust when columns appear / disappear based on your responsive settings.

Unfortunately, I can't remember the catalyst for this change vs. whatever the extension does by default. 

I *think* the reason we did this had something to do with the columns' contents wrapping vs truncating, but I can't be sure (terrible, I know... old age sucks).

I do remember that it creates (little-known) &lt;colgroup&gt; and child &lt;col&gt; elements under-the-hood. In fact, it looks like the way this works is NOT supported by HTML5, because width attributes on &lt;col&gt; elements are no longer supported, BUT we did test it across many browsers and devices.

### Example:

```ruby
table.table
  thead: tr
    th.all col-width="35%" Header1
    th.not-mobile col-width="45%" Header2
    th.all col-width="20%" Header3
```

### Explanation:

The "all" and "not-mobile" classes are part of the "default" Responsive extension and the col-width is the custom stuff.

If a screen size moves (or starts) below the threshold for "not-mobile" the "Header2" column will disappear and the other two columns will be adjusted with the same ratios to each other -- in this case: 35 / (35 + 20) = **63%** for Header1 and 20 / (35 + 20) = **37%** for Header3.