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
<td></td>
<td>POST</td>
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