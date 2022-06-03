Welcome to the nft_art wiki!

### What is the data-set about?
This data-set represents a collection of artworks from *NFT Showroom*, where digital art is distributed and auctioned. The data-set holds 4000+ NFTs (photos, GIFs, videos) from independent creators and can be found [here](https://www.kaggle.com/datasets/vepnar/nft-art-dataset).

### What does the data look like?
The data consists of following files:
* .csv file with 4190 instances x 15 features
incl. work titles, creators, pricing, year, NSFW classification
* Folders of listed art works: images (3021 files), videos (445 files), GIFs (651 files)


### What questions would you like to tackle with what kind of methods?
We would like to focus the project on images as artistic NFT material with the following possible goals:
* Training an image-based model using the provided images and their NSFW attribute (True/False) to predict whether an artwork would rank as NSFW or SFW; usable for an automated ranking of future art works being shared.

* Considering other indicators connected to NSFW pieces through Natural Language Processing, e.g. focussing on keywords used in titles such as "sexy".

* Making use of similarity functions to find possible stylistic sub-groupings of the images (relevant for data understanding and possibly usable for further processing), also combinable with the above.

* Attempting to predict pricing in order to find out how vendors tend to assign value to their work and assign starting prices to new pieces.
  
* Creating a targeted algorithm using intel on popularity of artworks (price if price is indicating what was paid, likes) to mark popular creators/art series and possibly bring attention to less popular ones.


### Open questions  
* For data understanding: 
  * Content difference between title and name column? 
  * Is the listed pricing the self-set price by the creator or the one paid after auctioning?
* Concerning project goal: 
  * How well is the NSFW recognition going to be able to deal with levels of abstraction or different artistic styles?
  * How can our model cope with such a rare event (only 3% of works listed as NSFW)?