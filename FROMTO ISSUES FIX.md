Yes—but these two files use p:selectOneMenu, unlike the previous h:selectOneMenu.

Do not apply the previous native-dropdown JavaScript to these components. PrimeFaces creates a separate visible options panel; modifying only the underlying <option> text could leave it out of sync.

For these two components, start with a UI-only width and text-wrapping correction. Keep all existing Java bindings, listeners, conditions and Ajax calls unchanged.

1. Update AccountsFromDropDown.xhtml

Add these three attributes to the existing <p:selectOneMenu>:

autoWidth="false"
styleClass="transfer-account-menu"
panelStyleClass="transfer-account-menu-panel"

The component becomes:

<p:selectOneMenu
    immediate="true"
    value="#{accountsFullDropdownBean.selectedFromAccountKey}"
    disabled="#{disabled}"
    valueChangeListener="#{accountsFullDropdownBean.accountFromChangeListener}"
    autoWidth="false"
    styleClass="transfer-account-menu"
    panelStyleClass="transfer-account-menu-panel">

    <f:selectItems
        value="#{accountsFullDropdownBean.accountFromItems}" />

    <p:ajax process="@this"
            update="@form" />

</p:selectOneMenu>

Preserve the exact existing valueChangeListener expression in your file if its spelling differs—the end of that expression is cut off in the first screenshot.

Leave the preceding <c:set> statements unchanged.

2. Update AccountsToDropDown.xhtml

Your screenshot shows three <p:selectOneMenu> occurrences.

Add the same three attributes to each one:

autoWidth="false"
styleClass="transfer-account-menu"
panelStyleClass="transfer-account-menu-panel"

For example, the first becomes:

<p:selectOneMenu
    immediate="true"
    value="#{accountsFullDropdownBean.selectedToAccountKey}"
    disabled="#{disabled}"
    valueChangeListener="#{accountsFullDropdownBean.accountToChangeListener}"
    autoWidth="false"
    styleClass="transfer-account-menu"
    panelStyleClass="transfer-account-menu-panel">

    <f:selectItems
        value="#{accountsFullDropdownBean.accountToItems}" />

    <p:ajax process="@this"
            update="@form" />

</p:selectOneMenu>

For the other two, retain their existing:

- rendered expressions.
- disabled expressions.
- Selected-account binding.
- accountToItems or accountFromItems binding.
- Listener and Ajax calls.

Do not replace those conditional components with the example above; only add the three styling attributes.

3. Add this CSS once

Place it at the bottom of midofficetools.css:

/* Stable field width independent of the longest account label. */
.ui-selectonemenu.transfer-account-menu {
    width: 100%;
    min-width: 0;
    box-sizing: border-box;
}

/* Keep the selected description inside the closed field. */
.ui-selectonemenu.transfer-account-menu
.ui-selectonemenu-label {
    overflow: hidden;
    white-space: nowrap;
    text-overflow: ellipsis;
}

/* Bound the opened panel to the viewport. */
.ui-selectonemenu-panel.transfer-account-menu-panel {
    max-width: calc(100vw - 2rem);
    box-sizing: border-box;
}

/* Allow full account descriptions to wrap inside the popup. */
.ui-selectonemenu-panel.transfer-account-menu-panel
.ui-selectonemenu-item {
    white-space: normal;
    overflow-wrap: anywhere;
}

Unlike the previous workaround, this does not truncate the account labels. It wraps long descriptions in the PrimeFaces panel.

The popup may be moved outside the form by PrimeFaces, so the panel CSS deliberately does not depend on a parent form selector.

4. Verify after deployment

Hard-refresh, then test:

1. Open both From and To menus.
2. Confirm long descriptions remain readable.
3. Select a From account and verify dependent To accounts refresh.
4. Confirm both listeners still receive the correct account keys.
5. Test registered transfers and transfer-inquiry screens, because they use different conditional branches.

No Java change or new label-shortening script is required for this approach. However, the screenshots show source code—not the actual failure on these two menus—so this is a targeted layout correction, not yet a verified fix. If either still fails, send its opened-menu screenshot and the computed width of .transfer-account-menu-panel.