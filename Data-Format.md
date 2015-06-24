Data format proposal for Schools

```javascript
{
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
        address: {
            street: 'String',
            city: 'String',
            zip: 'String'
        },
        contact: {
            email: 'String',
            name: 'String'
        },
        url: 'String',
        description: 'String',
        offer: 'String',
        type: 'String'
    }
}
```