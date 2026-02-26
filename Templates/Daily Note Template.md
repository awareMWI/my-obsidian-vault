#  <% moment(tp.file.title,'YYYY-MM-DD').format("dddd, DD MMMM YYYY") %>

<< [[<% fileDate = moment(tp.file.title, 'YYYY-MM-DD').subtract(1, 'd').format('YYYY-MM-DD') %>|Yesterday]] | [[<% moment(tp.file.title,'YYYY-MM-DD').format("YYYY") %>-W<% moment(tp.file.title, "YYYY-MM-DD").add(-1,'days').week() %>]] | [[<% fileDate = moment(tp.file.title, 'YYYY-MM-DD').add(1, 'd').format('YYYY-MM-DD') %>|Tomorrow]] >>


> [!tip] Quote of the Day
> <% tp.web.daily_quote() %>
**

>[!highlight]- Highlights Of The Day
>```dataview
> TABLE without ID file.link AS Notes, file.folder AS Folders
> FROM ""
> WHERE processed = false

**"On This Day..." Callout**

> [!NOTE]- On this Dayâ€¦
> ```dataview
> LIST
> FROM "Journal/01 - Daily"
> WHERE file.day.month = date(today).month
>Â Â Â AND file.day.day = date(today).day\
>Â Â Â AND file.day.year != date(today).year
> SORT file.day desc
> ```


