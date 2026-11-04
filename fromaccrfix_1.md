Worked for 29s

The screenshot shows more than a width issue: the blue selection area and account descriptions appear far below the field. This suggests either conflicting CSS or PrimeFaces’ hidden native dropdown becoming visible. My earlier width fix was insufficient.

Before adding more CSS, please run this in F12 → Console on the affected page:

(() => {
    const menu = document.querySelector(".transfer-account-menu");

    if (!menu) {
        console.log("transfer-account-menu class not found");
        return;
    }

    const panel = document.getElementById(menu.id + "_panel");

    const inspect = element => {
        if (!element) return null;
        const css = getComputedStyle(element);

        return {
            tag: element.tagName,
            class: element.className,
            width: css.width,
            height: css.height,
            position: css.position,
            display: css.display,
            overflow: css.overflow,
            clip: css.clip
        };
    };

    console.log(JSON.stringify({
        menu: inspect(menu),
        hiddenContainer: inspect(
            menu.querySelector(".ui-helper-hidden-accessible")
        ),
        nativeSelect: inspect(menu.querySelector("select")),
        panel: inspect(panel),
        firstItem: inspect(
            panel?.querySelector(".ui-selectonemenu-item")
        )
    }, null, 2));
})();

Send me the printed output. This will show whether the visible blue area belongs to the native <select> or the PrimeFaces popup, which need different fixes.

One confirmed weakness in the current code is width: 100%: it depends on the parent’s width and does not establish a stable dropdown width. PrimeFaces supports an explicit width with autoWidth="false", but that alone may not resolve the misplaced content shown here. 