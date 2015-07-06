# API Endpoints
All of the following data structures are based up on the [Geojson](http://geojson.org/)  format
 
## Data format proposal for Schools

```javascript
{
    uuid: number,
    type: 'Feature',
    geometry: {
        type: 'Point',
        coordinates: [
            number,
            number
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
                construction_work: false
            ],

            number_of_teachers: number,
            number_of_pupils: number,
            number_of_rooms: number,
            pupil_per_teacher: number,
            number_of_classes: number,
            number_of_provisional_rooms: number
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

## Data format proposal for Kitas

```javascript
{
    uuid: number,
    type: 'Feature',
    geometry: {
        type: 'Point',
        coordinates: [
            int,
            number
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
            available_places: number,
            waiting_list: 'string',
            number_of_nursery_nurse: number,
            kids_per_nursery_nurse: number,
            number_of_rooms: number,
            number_of_groups: number,
            food: {
                caterer: 'Sring',
                menu: [
                    'String',
                    'String'
                ]
            },
            puplic_transport: [
                'String',
                'String'
            ]
        },
    }
}
```

## Data format proposal for Playgrounds

```javascript
{
    uuid: number,
    type: 'Feature',
    geometry: {
        type: 'Point',
        coordinates: [
            int,
            number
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
            equipment: [
               'String',
               'String'
            ],
            under_constructoin_work: boolean,
            building_date: '2012-04-23T18:25:43.51Z',
            last_maintaining_date': '2012-04-23T18:25:43.51Z',
            size: '130',
            size_scale_unit': 'm²',
            puplic_transport: [
                'String',
                'String'
            ]
        },
    }
}
```