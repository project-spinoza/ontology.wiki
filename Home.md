# Running Ontology Example.
Download or clone the Ontology project from the given link [Ontology Example](https://github.com/project-spinoza/ontology.git)
After downloading, import the project using any IDE( Eclipse etc). Run `Main.java` file. 
### Settings of Main.java file
The `Main.java` file will contains the following code `(new TermOntologyMatcher("coffee.txt", "ontologies.json")).matchTerms();` it matches coffee data(coffee.txt) with ontologies data(ontologies.json).
### Result
After running `Main.java` file the result will be stored in `results.txt` file.
`{
    "results": [
        {
            "parent": "Eateries",
            "childs": [
                {
                    "term": "coffee",
                    "title": "McDonald&#039;s",
                    "description": "...",
                    "tags": "restaurant, fast-food, hamburgers, chicken, french-fries, soft-drinks, coffee, milkshakes, salads, desserts, breakfast, hamburger-fast-food-restaurants, mcdonaldscorp, mcdonalds, mcdonaldsarabia, mcdnytristate, mcdonaldsuk, mcdonalds_br",
                    "frequency": "90",
                    "overAllFrequency": "1"
                },
                {
                    "term": "dessert",
                    "title": "John&#039;s Incredible Pizza",
                    "description": "...",
                    "tags": "incredipizza, entertainment, restaurant, all-you-can-eat-buffet-restaurant, pizza, pasta, soup, salad, drinks, dessert",
                    "frequency": "2",
                    "overAllFrequency": "1"
                }
            ]
        },
        {
            "parent": "Sweets",
            "childs": [
                {
                    "term": "coffee",
                    "title": "Nestlé",
                    "description": "...",
                    "tags": "baby-food, coffee, dairy-products, breakfast-cereals, confectionery, bottled-water, ice-cream, pet-foods, nestlé-s.a, nestle",
                    "frequency": "18",
                    "overAllFrequency": "1"
                }
            ]
        },
        {
            "parent": "Gyms",
            "childs": [
                {
                    "term": "health",
                    "title": "Fitness Quest 10",
                    "description": "...",
                    "tags": "fitnessquest10, fitness-quest-10, health, fitness, pilates, personal-training, group-training, massage",
                    "frequency": "2",
                    "overAllFrequency": "1"
                },
                {
                    "term": "cycling",
                    "title": "Brick Bodies",
                    "description": "...",
                    "tags": "brickbodiesfit, brick-bodies, neighborhood-gyms, kickboxing, dance, cycling, extreme-brickover-weight-loss-program",
                    "frequency": "1",
                    "overAllFrequency": "1"
                }
            ]
        },
        {
            "parent": "Newspaper",
            "childs": [
                {
                    "term": "health",
                    "title": "The Sacramento Observer",
                    "description": "...",
                    "tags": "sacobserver, sacramento-observer, california, african-american, census, thursday, the-observer-media, daily-digital, health, national, sports, entertainment",
                    "frequency": "10",
                    "overAllFrequency": "1"
                },
                {
                    "term": "shopping",
                    "title": "The Cincinnati Enquirer",
                    "description": "...",
                    "tags": "enquirer, gannet-company, the-cincinnati-enquirer, daily, greater-cincinnati, ohio, ourtown-magazine, advertising, automotive, real-state, rental, health, shopping, flagship",
                    "frequency": "1",
                    "overAllFrequency": "1"
                },
                {
                    "term": "art",
                    "title": "Napa Valley Register",
                    "description": "...",
                    "tags": "naparegister, napa, valley-register, california, entertainment, hard-news, propaganda, gossip, art, wine, obits, sports",
                    "frequency": "2",
                    "overAllFrequency": "1"
                }
            ]
        },
        {
            "parent": "Women",
            "childs": [
                {
                    "term": "health",
                    "title": "Health",
                    "description": "...",
                    "tags": "goodhealth, health-magazine, health",
                    "frequency": "2",
                    "overAllFrequency": "1"
                },
                {
                    "term": "more",
                    "title": "More",
                    "description": "...",
                    "tags": "moremag, more",
                    "frequency": "1",
                    "overAllFrequency": "1"
                }
            ]
        },
        {
            "parent": "Health",
            "childs": [
                {
                    "term": "health",
                    "title": "Real Simple",
                    "description": "...",
                    "tags": "realsimple, real-simple, time-inc, homekeeping, magazine, lifestyle, health, fashion, beauty, food",
                    "frequency": "2",
                    "overAllFrequency": "1"
                }
            ]
        },
        {
            "parent": "Health and Fitness",
            "childs": [
                {
                    "term": "health",
                    "title": "YogaDork",
                    "description": "...",
                    "tags": "goodhealth, health, fitness, yogadork",
                    "frequency": "14",
                    "overAllFrequency": "1"
                }
            ]
        },
        {
            "parent": "Blog",
            "childs": [
                {
                    "term": "health",
                    "title": "Health and Fitness",
                    "description": "...",
                    "tags": "fitness, health, goodhealth, menshealth",
                    "frequency": "2",
                    "overAllFrequency": "1"
                }
            ]
        },
        {
            "parent": "Rugby football",
            "childs": [
                {
                    "term": "wales",
                    "title": "Wales",
                    "description": "...",
                    "tags": "wales-national-rugby-union-team, wales, wales-rugby, wales-rugby-football-union, the-prince-of-wales&#039;s-feathers, welshrugbyunion, iamwales, rugby",
                    "frequency": "1",
                    "overAllFrequency": "1"
                }
            ]
        },
        {
            "parent": "Soccer",
            "childs": [
                {
                    "term": "wales",
                    "title": "Wales",
                    "description": "...",
                    "tags": "fawales, wales, togetherstronger, football, football-association, fifa, soccer, faw, football-association-of-wales, w",
                    "frequency": "1",
                    "overAllFrequency": "1"
                },
                {
                    "term": "italy",
                    "title": "Italy",
                    "description": "...",
                    "tags": "figcmedia, italy, italian, association-football, fifa, figc, italian-football-federation, champion, world-cup-winner, 1934, 1938, 1982, 2006, olympic-football, european-championship",
                    "frequency": "1",
                    "overAllFrequency": "1"
                }
            ]
        },
        {
            "parent": "Golf",
            "childs": [
                {
                    "term": "wales",
                    "title": "Wales",
                    "description": "...",
                    "tags": "golfunionwales, wales, guw, catsash, teamwales, golf-union-of-wales, outdoor, golf, olympicgolf, international-golf-federation, ball-games, golfchat",
                    "frequency": "1",
                    "overAllFrequency": "1"
                }
            ]
        },
        {
            "parent": "Field hockey",
            "childs": [
                {
                    "term": "wales",
                    "title": "WALES",
                    "description": "...",
                    "tags": "england-hockey, hockeywales, rushhockeywales, european-hockey-federation, wales, fih_hockey, field-hockey, ihf, international-hockey-federation",
                    "frequency": "1",
                    "overAllFrequency": "1"
                },
                {
                    "term": "italy",
                    "title": "ITALY",
                    "description": "...",
                    "tags": "federhockey, gli-azzurri, the-blues, italy, italian-hockey-federation, european-hockey-federation, eurohockey-nations-challenge-winner, fih_hockey, field-hockey, ihf, international-hockey-federation",
                    "frequency": "1",
                    "overAllFrequency": "1"
                }
            ]
        },
        {
            "parent": "England",
            "childs": [
                {
                    "term": "wales",
                    "title": "Premier League",
                    "description": "...",
                    "tags": "premierleague, eplstuff, premier-league, england, wales, barclays-premier-league, epl, bpl, english-premier-league, arsenal, chelsea, liverpool, manchester-united, big-four",
                    "frequency": "1",
                    "overAllFrequency": "1"
                }
            ]
        },
        {
            "parent": "Ice Hockey",
            "childs": [
                {
                    "term": "italy",
                    "title": "Italy",
                    "description": "...",
                    "tags": "the-blue-team, azzurri, federazione-italiana-sport-del-ghiaccio, fisg_it, italy, fisg, international-ice-hockey-federation, iihfhockey, supporticehockey, iihfworlds, iihf, pond-hockey",
                    "frequency": "1",
                    "overAllFrequency": "1"
                }
            ]
        },
        {
            "parent": "Serie A",
            "childs": [
                {
                    "term": "italy",
                    "title": "Udinese Calcio",
                    "description": "...",
                    "tags": "the-little-zebras, zebrette, white-blacks, bianconeri, udinese_1896, udinese-calcio, seriea_tim, seriealive, transferscalcio, italy, italian-club, italian, uefa, italian-football-league-system, uefa-intertoto-cup-winner, mitropa-cup-winner",
                    "frequency": "19",
                    "overAllFrequency": "1"
                }
            ]
        },
        {
            "parent": "Italy",
            "childs": [
                {
                    "term": "italy",
                    "title": "Serie A",
                    "description": "...",
                    "tags": "seriea_tim, serie-a, serie-a-tim, telecom-italia, serieatim, seriea, seriealive, transferscalcio, italy, italian-club, italian, uefa, italian-football-league-system, lega-calcio",
                    "frequency": "1",
                    "overAllFrequency": "1"
                }
            ]
        },
        {
            "parent": "Cricket",
            "childs": [
                {
                    "term": "italy",
                    "title": "Italy",
                    "description": "...",
                    "tags": "italy-national-cricket-team, italy, italy-cricket, associate-member-of-icc",
                    "frequency": "1",
                    "overAllFrequency": "1"
                }
            ]
        },
        {
            "parent": "VolleyBall",
            "childs": [
                {
                    "term": "italy",
                    "title": "Italy",
                    "description": "...",
                    "tags": "federvolley, italy, federazione-italiana-pallavolo, fivb, volleyball, fivbvolleyball, world-cup-winner, world-championship-winner, olympic-games-winner, world-league-winner, european-championship-winner",
                    "frequency": "1",
                    "overAllFrequency": "1"
                }
            ]
        },
        {
            "parent": "Watches",
            "childs": [
                {
                    "term": "louisvuitton",
                    "title": "Louis Vuitton",
                    "description": "...",
                    "tags": "louisvuitton, ready-to-wear, shoes, watches, jewellery, accessories, sunglasses, books",
                    "frequency": "1",
                    "overAllFrequency": "1"
                }
            ]
        },
        {
            "parent": "Shoes",
            "childs": [
                {
                    "term": "shopping",
                    "title": "SAS Shoemakers",
                    "description": "...",
                    "tags": "sas-shoemakers, shopping, footware, shoes, boots, womens-shoes",
                    "frequency": "2",
                    "overAllFrequency": "1"
                }
            ]
        },
        {
            "parent": "Shopping mall",
            "childs": [
                {
                    "term": "shopping",
                    "title": "El Con Center",
                    "description": "...",
                    "tags": "elconcenter, shoppingmall, shopping",
                    "frequency": "1",
                    "overAllFrequency": "1"
                }
            ]
        },
        {
            "parent": "Lifestyle",
            "childs": [
                {
                    "term": "shopping",
                    "title": "Shopping mall",
                    "description": "...",
                    "tags": "shoppingmall, shops, shopping, complex",
                    "frequency": "2",
                    "overAllFrequency": "1"
                }
            ]
        }
    ]
}`

