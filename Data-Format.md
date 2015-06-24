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
    created_at: '2012-04-23T18:25:43.51Z',
    last_updated: '2012-04-23T18:25:43.51Z',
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
        additional_information: {
            offer: [
                main_subjects: [
                    'String',
                    'String'
                ],
                foreign_languages: [
                    'String',
                    'String'
                ],
                outdoor_activities: [
                    'String',
                    'String'
                ],
                freetime_activities: [
                    'String',
                    'String'
                ],
                special: [
                    'String',
                    'String'
                ],
                constructoin_work: false
            ],

            number_of_teachers: int,
            number_of_pupils: int,
            number_of_rooms: int,
            pupil_per_teacher: int,
            number_of_classes: int,
            number_of_provisional_rooms: int
            food: {
                caterer: 'Sring',
                menu: [
                    'String',
                    'String'
                ]
            },
            type_of_school: 'String',
            kind_of_school: 'String',
            puplic_transport: [
                'String',
                'String'
            ]
        },
    }
}
```