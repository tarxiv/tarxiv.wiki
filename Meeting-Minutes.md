## 2025-06-03

### Agenda 
* [PR #22](https://github.com/tarxiv/tarxiv/pull/22)
* :brain: Reminder to not push API keys on GH - this is an open repo!
* [HFS] How are the metadata from different sources aggregated after every pull of data?

* [KH] Once we settle metadata, windows, and integrate you guys' feedback I can start bulk pulls
   - What type of "science" test do we want to do before this?
      * Grab LC data from database:
         - By name
         - By date + type + filter
      * Other?

* Prioritize ToDo:
   - Front end
   - Create email client to replace the Gmail 

:crab: I am onboarding Jack (RSE) next week **we need to split tasks** and see what would be best for him to work on first.

:warning: Julien needs to give him access to DB. I can give him access to the TarXiv Org. 

---


## 2025-04-23
Kyle (K), Julien (J), Heloise (H)

### Agenda
* [PR15](https://github.com/tarxiv/tarxiv/pull/15)
* Is OAC Schema good for everyone?

### Minutes
H: presented the OAC schema and [PR15](https://github.com/tarxiv/tarxiv/pull/15). 

K: The object document (summarising the core data of the object such as ra, dec, metadata and _sources_) will be decoupled from the lightcurve document.
 * The max size of a document is 20 megabyte. We will have to be careful not to reach that
 * It is extra load to do subqueries on the documents so if someone just wants to know if something exists in DB or fetch all type II then if we don't decouple the docs we will fetch _everything_ including LC data every time. 

Otherwise HKJ **approve OAC Schema**. The `photometry` key will be decoupled in a separate document.

K: **New Agenda Point. Email credentials** through Gmail are a bit of a pain and we will need an alternate solution for production. 
Right now every time we restart the process someone has to manually open a browser and click accept. 
K: suggested that we create our own email client server to get the TNS emails. 
J: volunteered to look into that.
HKJ agree this is more of a meidum term thing and for testing now Gmail is fine. 

K: Refactoring the `lightcurves.py` code to be more Object Oriented would be good to abstract away annoying things and make it easier to grow later. Create a TarXiv_LC Object and have different method for different sources (ZTF, ATLAS, etc…) 

K: **New Agenda Point. Other Metadata** like redshift etc... what other bits of information do we want to put in the `Object document`? 
J: Should start barebones and expand later
H: Sherlock can get big quick but useful
K: **Could create a separate Sherlock Collection**
H: Great idea but later and would do that within the ACME collaboration framework. 

H: **New Agenda Point. Testing** not clear how works. 
J: explained that just running the file where the ``>>>`` tests are should work
K: more expanded tests needed to test server interactions etc.. 

### TODO 
HKJ agreed on the followin TODO list:
- [ ] K Update the TarXib_DB object to abide by the Schema
- [ ] H send clear details of the schema
- [ ] J create mapping ZTF to Tarxiv photometry doc 
- [ ] K: decouple the collections 
- [ ] J: email client alternative [Low Priority]
- [ ] K: Refactor lightcurves.py to be OO so easier to expand [Low Priority right now]

Added by H when writing notes;
- [ ] Approve [PR15](https://github.com/tarxiv/tarxiv/pull/15) before K does refactoring. 

H will poke at the end of the week and through next week. 


