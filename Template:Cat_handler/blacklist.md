<noinclude>**Actual code of this blacklist:**

    </noinclude>{{if pagename
    <!-- Start of blacklist -->

    | Wikipedia:Template messages/* = hide   <!-- Don't categorise on its subpages -->
    | /archiv* = hide   <!-- Don't categorise on /archive pages -->

    <!-- Don't categorise on centralised cascade page or its subpages -->
    | Wikipedia:Cascade-protected items/+ = hide

    | Main Page = hide   <!-- Don't categorise the main page -->

    <!-- End of blacklist -->
    | page = {{{page|}}}   <!-- Never change this one, see the doc -->
    }}<noinclude>

</noinclude>