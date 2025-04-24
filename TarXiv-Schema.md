The TarXiv Schema follows a very similar **but not exactly the same** format to the [Open Astronomy Catalogue Schema](https://github.com/astrocatalogs/schema).

The database is currently split into **two collections**, both indexed on the TNS name. 
* An Object collection. It contains documents summarising the main information about each astrophysical event (see below)
* A Lightcurve collection. This contains documents holding the lightcurve information (see below)

## Object Document format
Here is a **working** example. The key difference is in the first key which **omits** the `SN` or `AT` designation which can be found in the `name`. That is because **we don't want the index to change after classification**

```
  {"2025XXX":{
        "schema":"https://github.com/astrocatalogs/schema/README.md", 
        "name":"AT2025XXX",
        'sources': [{'name': 'atlas_twb', #ATLAS Transient Web Server,
                    'bibcode': 10.1088/1538-3873/ab936e,
                    'reference': Smith et al. 2020,
                    'alias': '1' 
                    },
                    {'name': 'atlas_survey', #ATLAS Survey 
                    'bibcode': 10.1088/1538-3873/aabadf,
                    'reference': Tonry et al. 2018,
                    'alias': '2' 
                    }
                   ],

        'alias': [{'value': 1105543940060100900, # Unique 19 digit ID in the ATLAS server
                   'source': '1'},
                  {'value': ATLAS25xxx, # ATLAS designation quoted in TNS  
                   'source': '2'},
                 ],

        'ra': [{'value': 45.5, 
                'u_value': 'degrees', 
                'source': '1'}],

        'dec': [{'value': 45.5, 
                 'u_value': 'degrees', 'source': '1'}],

        'discoverer': [{'value': 'tbd', # from TNS?
                        'source': 'tbd'# from TNS?
                       }
                      ],
        'redshift': [{'value': 'tbd', # from TNS or sherlock if exists
                      'source':
                     }
                     ], 
            }
}
```

## Lightcurve Document Format
In the OAC schema the lightcurve is found in the main document under the `photometry` key. 
Here we decouple the two but keep the same format so the photometry document will be

```
{"AT2025XXX":{
        "photometry": [{'time': 60783.11316345,
                        'magnitude': 18.683,
                        'e_magnitude': 0.173,
                        'band': 'o',
                        'telescope': '04a',
                        'upperlimit': False,
                        'survey': 'ATLAS'},
                       {'time': 60787.11842145,
                        'magnitude': 18.588,
                        'e_magnitude': 0.16,
                        'band': 'o',
                        'telescope': '04a',
                        'upperlimit': False,
                        'survey': 'ATLAS'},
                      ]
                    }
}

```

## Future collections

In the future we will want to add a Sherlock collection. Best to do this in the ACME framework. 