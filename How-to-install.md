Add this pack to your server: https://steamcommunity.com/sharedfiles/filedetails/?id=2794626429
Make sure the keys are within the "Keys" folder within root server. 

Start up server to make sure everything loads. 
Once loaded shutdown the server. 

Head to your "profiles" folder located within root server files. 
Head over to "profiles\FreezeMining\Mining" and look for config.json

Edit the config to your liking they must add up to 100. 
`
        {
            "actionText": "Mine for Gold Ore",
            "max_mine": -1,
            "enabledTypes": [
                "FreezeNode_gold"
            ],
            "itemsProbabilities": [
                {
                    "item": "Freezestone_gold",
                    "probability": 70
                },
                {
                    "item": "Stone",
                    "probability": 30
                }
            ]
        },
`
