# Contrat d'interface

<table>

<tr>
<th>METHOD</th>
<th>ENDPOINT</th>
<th>HEADER</th>
<th>QUERY PARAMETER</th>
<th>BODY</th>
<th>RESPONSE</th>
</tr>

<tr>
<td>GET</td>
<td>/masterpieces</td>
<td>Authorization: Bearer <i>token<i/></td>
<td></td>
<td></td>
<td>

```json
[
    {
        "id": "8be5560b-e932-49f0-9d1b-15a494da0845",
        "movie_id": 1105,
        "owner": 1
    }
]
```

</td>
</tr>

<tr>
<td>POST</td>
<td>/masterpieces</td>
<td>Authorization: Bearer <i>token<i/></td>
<td></td>
<td>

```json
{
    "movie_id": 110
}
```

</td>
<td>

```json
{
    "id": "8be5560b-e932-49f0-9d1b-15a494da0845",
    "movie_id": 110,
    "owner": 1
}
```

</td>
</tr>

</table>