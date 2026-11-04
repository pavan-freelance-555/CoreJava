This output confirms that the dropdown you inspected does not have transfer-account-menu applied. Its rendered HTML contains:

class="ui-selectonemenu ui-widget ui-state-default ui-state-focus"
style="min-width: 657.5px;"

Therefore, your custom CSS does not match this dropdown. The inline min-width also needs overriding to control its width.

1. Test this immediately in Console

Keep the same dropdown selected in Elements, then run:

(() => {
    const menu = $0.closest(".ui-selectonemenu");

    if (!menu) {
        console.log("Inspect the dropdown field first.");
        return;
    }

    menu.classList.add("transfer-account-menu");
    menu.style.setProperty("width", "700px", "important");
    menu.style.setProperty("min-width", "0", "important");
    menu.style.setProperty(
        "max-width", "calc(100vw - 32px)", "important"
    );

    const panel = menu.ownerDocument.getElementById(menu.id + "_panel");

    if (panel) {
        panel.classList.add("transfer-account-menu-panel");
        panel.style.setProperty("width", "700px", "important");
        panel.style.setProperty("min-width", "0", "important");
        panel.style.setProperty(
            "max-width", "calc(100vw - 32px)", "important"
        );
    }

    console.log("Applied to:", menu.id);
})();

Close and reopen the dropdown. This test lasts until a refresh or AJAX replacement.

2. Apply the permanent XHTML change

On the <p:selectOneMenu> that renders this field, add or update these attributes, preserving its existing value, listener, items, and AJAX settings:

autoWidth="false"
styleClass="transfer-account-menu"
panelStyleClass="transfer-account-menu-panel"
style="width:700px; min-width:0; max-width:calc(100vw - 32px);"

If styleClass already contains other classes, keep them and append transfer-account-menu.

Replace your previous dropdown CSS with:

.ui-selectonemenu.transfer-account-menu {
    width: 700px !important;
    min-width: 0 !important;
    max-width: calc(100vw - 32px);
    box-sizing: border-box;
}

.ui-selectonemenu.transfer-account-menu
.ui-selectonemenu-label {
    display: block;
    box-sizing: border-box;
    padding-right: 2.5rem;
    overflow: hidden;
    white-space: nowrap;
    text-overflow: ellipsis;
}

.ui-selectonemenu-panel.transfer-account-menu-panel {
    width: 700px !important;
    min-width: 0 !important;
    max-width: calc(100vw - 32px);
    box-sizing: border-box;
}

.ui-selectonemenu-panel.transfer-account-menu-panel
.ui-selectonemenu-item {
    white-space: normal;
    overflow-wrap: anywhere;
}

Apply the attributes to both AccountsFromDropDown.xhtml and AccountsToDropDown.xhtml if both fields need this behavior.

After deployment, inspect again: the rendered class must contain transfer-account-menu. If it remains absent, check which XHTML include actually renders that field. This addresses the confirmed selector and width problems; the live test will show whether the displaced blue area has an additional cause.