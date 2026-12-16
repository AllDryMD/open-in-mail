# open-in-mail

One static page that opens an email in Apple Mail. The email's Message-ID goes after the `#`,
so it is never sent to the server. The page stores nothing and contacts nothing.

`https://alldrymd.github.io/open-in-mail/?<tag>#<url-encoded Message-ID>`

`<tag>` is a short hash, different for each email, so that a browser loads the page anew for each.
