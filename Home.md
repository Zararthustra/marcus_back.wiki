# Contrat d'interface

<table>

<tr>
<th>ENDPOINT</th>
<th>METHOD</th>
<th>HEADER</th>
<th>QUERY PARAMETER</th>
<th>BODY</th>
<th>RESPONSE</th>
</tr>

<tr>
<td>/masterpieces</td>
<td>GET</td>
<td></td>
<td>user_id<br><strong>optional</strong></td>
<td></td>
<td>

```json
{
    "total": 1,
    "data": [
        {
            "movie_id": 100,
            "position": 1
        }
    ]
}
```

</td>
</tr>

<tr>
<td></td>
<td>POST</td>
<td>Authorization: Bearer <i>token<i/></td>
<td></td>
<td>

```json
{
    "movie_id": 101,
    "position": 2
}
```

</td>
<td>

```json
{
    "message": "Movie 101with position 2 successfully added to Masterpiece."
}
```

</td>
</tr>

<tr>
<td>/watchlists</td>
<td>GET</td>
<td></td>
<td>user_id<br><strong>optional</strong></td>
<td></td>
<td>

```json
{
    "total": 1,
    "data": [
        {
            "movie_id": 254
        }
    ]
}
```

</td>
</tr>

<tr>
<td></td>
<td>POST</td>
<td>Authorization: Bearer <i>token<i/></td>
<td></td>
<td>

```json
{
    "movie_id": 101
}
```

</td>
<td>

```json
{
    "message": "Movie 105 successfully added to Watchlist."
}
```

</td>
</tr>

</table>