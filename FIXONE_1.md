Worked for 11s

The root cause is that a.displayLabel contains HTML markup, but it is being used as a dropdown’s text label.

For example, the backend supplies:

Account 5480012 - First Holder&<br/>Second Holder

That mixes two things:

- Business data: account number and holder names.
- Presentation markup: <br/> for a line break.

Your screenshot shows that markup being displayed literally. This is different from the earlier Chrome problem involving very long labels.

Setting:

itemLabelEscaped="false"

does not guarantee that every dropdown rendering path will interpret HTML. A dropdown label is best treated as plain text. We cannot determine the exact escaping stage from the screenshot alone.

Best generic UI-only fix

Normalize the known line-break separators in the label expression, and keep escaping enabled.

Unlike the earlier fn:replace solution, this handles:

<br>
<br/>
<br />
<BR/>
&<br/>

Replace your existing <f:selectItems> with:

<f:selectItems
    value="#{entitlement.accounts}"
    var="a"
    itemValue="#{a}"
    itemLabel="#{empty a.displayLabel
                 ? ''
                 : a.displayLabel.replaceAll(
                     '(?i)&amp;?&lt;br[ ]*/?[ ]*&gt;',
                     ', '
                   )}"
    itemLabelEscaped="true" />

No Java source change or extra namespace is required. The expression calls the existing Java String.replaceAll() method through EL.

The XHTML entities are decoded before the regular expression runs. Its actual pattern is:

(?i)&?<br[ ]*/?[ ]*>

It matches a line-break tag, case-insensitively, including the optional preceding & separator shown in your data.

Result:

Account 5480012 - First Holder, Second Holder

What remains unchanged

itemValue="#{a}"

Therefore, the account object submitted to JSF, converter, selected-account binding and action remain unchanged. Only the displayed label is normalized.

For reuse across screens, put this label expression in your shared dropdown Facelets component. That gives one place to maintain the rule, without Java changes.

Avoid a global “render all labels as HTML” fix or removing every HTML-looking fragment with a broad regex. Normalize only the known separators and display the remaining account data as text.

This solution preserves all holder names; it does not truncate long descriptions. Width and wrapping, if still problematic, should be handled separately.