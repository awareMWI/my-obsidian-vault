Count and References
```sql
// {
// 'count': count(*[_type == "campus"]),
// 'references': count(*[references(*[_type == "campus"]._id)])
// }
```
Current slug item
```sql
// *[_type == "superstart" && content.prefixSlug.slug.current == $slug]{
// ...,
// }
```

```sql
*[defined(content.closedWaitList) || defined(content.freePlugPlay) || defined(content.plugPlay)]{
  _id,
  title,
  _type
}
```

```sql
// *[_type in ["move", "mix", "superstart", "engage"] && (
//   count(closedWaitList) > 0 || 
//   count(freePlugPlay) > 0 || 
//   count(plugPlay) > 0 ||
//   content.closedWaitList != null
// )]{
//   _id,
//   _type,
//   title,
//   "year": select(
//     defined(content.dates.eventStart) => content.dates.eventStart,
//     defined(dates.eventStart) => dates.eventStart,
//     "Unknown"
//   ),
//   "ghosts": {
//     "waitlist": defined(closedWaitList) || defined(content.closedWaitList),
//     "freePlug": defined(freePlugPlay) || defined(content.freePlugPlay),
//     "plug": defined(plugPlay) || defined(content.plugPlay)
//   }
// }
```
find refence number
```sql
// *[_id == "b55e63af-4273-4d2f-955e-9e2b1ffff1e2"][0]

```