The embedding page is a 2D representation of all patches in the system, where 
patches perceived to be similar by the model are plotted closely together, and 
updates as the model trains.

### Embedding Page UI
---
![Embedding Page UI](images/Embedding_UI.png)

When hovering over a dot, a preview of the patch is shown and subsequently clicking 
on the dot takes the user to the [annotation page](https://github.com/Rexmiao/QA-documentation/wiki/Annotation-Page) centered around that patch.

### Information bar
---
The Information bar contains metadata information for the embedding page.

![Embedding Page UI Information Bar](images/Embedding_UI_Information_Bar.png)

The user could adjust the numbers of patches (*Patch Number*) plotted on the embedding table by *Embed Slider*.
*Latest ID* is the newest model number trained by the user; *Current ID* is the model number that the current
embedding plot employs. The user can change *Selected ID* to *Re_embed* a new embedding plot as the user is interesting in
looking at the embedding plot of other model numbers. For example, the user usually will *Re_embed* as there is a later classier
available. The user is also able to *Select ID* and then *View Embedding*, which is very useful to compare the difference between
embedding plots of different models

Note: *Re_embed* does not automatically update the embedding plot, the user needs to click *View Embedding* to update the page.
