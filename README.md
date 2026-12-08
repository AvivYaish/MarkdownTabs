# MarkdownTabs
A minimalist implementation of single-file markdown tabs.
Works with VSCode's and Joplin's side-by-side preview modes (among others), and falls back to collapsible summaries when unsupported.

<center>

![Works with VSCode's side-by-side Markdown preview.](PreviewVSCode.png)

![Works with Joplin's side-by-side Markdown preview.](PreviewJoplin.png)

![Falls back to collapsible summaries when unsupported, e.g., on VSCode's hybrid editor.](PreviewVSCodeFallback.png)

</center>

# T1

<details name=t open><summary>Show</summary>

Tab 1 content.

</details>

# T2

<details name=t open><summary>Show</summary>

Tab 2 content.

</details>

# T3

<details name=t open><summary>Show</summary>

Tab 3 content.

</details>

<details class=tabs hidden>
<summary>Preview styles</summary>

<style>
@keyframes tab{0%{visibility:hidden}}
@supports(scroll-marker-group:before){
  :has(>h1[id]~h1[id]~.tabs){
    columns:1;gap:0;overflow-x:auto;scrollbar-width:none;scroll-snap-type:x mandatory;
    scroll-marker-group:before;scroll-marker-group:before tabs;

    &::scroll-marker-group{display:flex;gap:.25rem;block-size:2.25rem;overflow:auto hidden;scrollbar-width:none}
    >*{animation:tab 2 alternate both;animation-timeline:view(inline 1px)}
    >details:is([name=t],[id=t]){>summary{display:none}&::details-content{content-visibility:visible}}

    >h1[id]{scroll-snap-align:start;~h1[id]{break-before:column}
      &::scroll-marker{content:attr(id);visibility:visible;flex:none;padding:.25em .75em;border:1px solid GrayText;
        color:inherit;font:1rem/1.25 system-ui;text-decoration:none;text-transform:uppercase}
      &::scroll-marker:target-current{box-shadow:inset 0 -3px Highlight}
      &::scroll-marker:focus-visible{outline:2px solid Highlight;outline-offset:-2px}
    }
  }
}
</style>

</details>

