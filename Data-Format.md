Data format proposal for Schools

```javascript
{
    uuid: int,
    type: 'Feature',
    geometry: {
        type: 'Point',
        coordinates: [
            int,
            int
        ]
    },
    properties: {
        name: 'String',
        website: 'String',
        address: {
            street: 'String',
            district: 'string',
            city: 'String',
            zip: 'String'
        },
        contact: {
            email: 'String',
            name: 'String',
            phone: 'string',
            fax: 'string'
        },
        description: 'String',
        offer: [
            foreign_languages: [
                'String',
                'String'
            ],
            special: [
                'String',
                'String'
            ]
        ],
        type_of_school: 'String',
        kind_of_school: 'String',
        puplic_transport: [
            'String',
            'String'
        ]
    },
    created_at: '2012-04-23T18:25:43.51Z',
    last_updated: '2012-04-23T18:25:43.51Z'
}
```