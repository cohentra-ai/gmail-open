# gmail-open

One static page that opens a Gmail thread in the Gmail app on iOS. Telegram allows only
https links on bot buttons, so DL's mail triage bot links here and the page hands over to
`googlegmail://`: `https://cohentra-ai.github.io/gmail-open/#t=<thread id>&a=<account number>`.
The page holds no data; the thread ID stays in the URL fragment, which is never sent to a server.
