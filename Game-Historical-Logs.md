![](https://github.com/kaikoehn/tomato-trade/blob/master/ImageWiki/19.png)

1. The **Export CSV** button will export all the historical log of the game to a CSV field.
2. The **Show/Hide Filters** button will show/hide filters to allow the logs to be filtered.
3. The **Historical Logs** table shows each one of operations registered during the course of the game. Below will be explained the information displayed. 

  * **Round** shows the round where the action was registered.
  * **OfferId** shows the id of the offer. Only the one showing a OfferId are offer logs. Those containing the “status” word, will show logs related to changes in the prognosis, changing to another round, creating stats for players.
  * **Usersender** shows the player that send the offer. For those logs that are not offers, it will show some info about the action that created the log. 
  * **Userreceiver** shows the player who receives the offer. Those logs that are not offers might show some extra information.
  * **State** shows the offer state. This might be:
    * “**Open/recalled-open**” (Gray),
    * “**Accepted**” (Gray)
    * “**Confirmed**” (Green)
    * “**Declined**” (Red)
    * Non state are related to non-offer logs (Gray).

  * **Offer** shows the quantity of tomatoes and the price of the offer.
  * **TimeStamp** shows the time where the offers where sent, accepted, etc.