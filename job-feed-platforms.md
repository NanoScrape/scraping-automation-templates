# job-feed: every board and how to select it

Generated from [job-feed](https://apify.com/santamaria-automations/job-feed) 0.9.210 (2026-11-23) by `scripts/gen_jobfeed_platforms.py`. Do not edit by hand; the generator is re-run when job-feed adds or removes boards.

**How to pick boards**
- `countries` (for example `CH`, `UK`, `US`): runs every **Tier 1** board of that country, plus Indeed, Glassdoor and LinkedIn (`includeGlobalBoards`, on by default).
- `platforms` (`extraPlatforms` in the n8n templates): any ID from the tables below, for example `cwjobs-uk, totaljobs-uk` or `remotive`.
- `includeRegionalBoards`: `nearby` adds the small regional boards around your `location`; `all` adds every Tier 2 board of your countries.
- Company career pages: `companyUrls` or `careerSites`, see [Company career sites](#company-career-sites).

142 sources: 139 job boards in 38 countries plus international and remote boards, and 3 company-website sources. Prices per board: the [Supported boards](https://apify.com/santamaria-automations/job-feed#supported-boards) table on the actor page. Retired (skipped with a warning if you name them): `guardianjobs-uk`.

## Countries

[Algeria](#algeria) · [Australia](#australia) · [Austria](#austria) · [Belgium](#belgium) · [Canada](#canada) · [Chile](#chile) · [Croatia](#croatia) · [Czech Republic](#czech-republic) · [Denmark](#denmark) · [France](#france) · [Germany](#germany) · [Ghana](#ghana) · [Greece](#greece) · [Hungary](#hungary) · [India](#india) · [Ireland](#ireland) · [Italy](#italy) · [Japan](#japan) · [Netherlands](#netherlands) · [Nigeria](#nigeria) · [Norway](#norway) · [Philippines](#philippines) · [Poland](#poland) · [Portugal](#portugal) · [Romania](#romania) · [Russia](#russia) · [Slovakia](#slovakia) · [South Africa](#south-africa) · [South Korea](#south-korea) · [Spain](#spain) · [Sweden](#sweden) · [Switzerland](#switzerland) · [Taiwan](#taiwan) · [Thailand](#thailand) · [Tunisia](#tunisia) · [Ukraine](#ukraine) · [United Kingdom](#united-kingdom) · [United States](#united-states) · [International](#international) · [Remote](#remote) · [Middle East](#middle-east)

## Algeria (`DZ`)

| ID (`platforms`) | Board | Tier 1 | How it runs |
|---|---|:---:|---|
| `emploitic-dz` | [emploitic.com](https://emploitic.com) | no | name it, or `includeRegionalBoards`: `all` |

## Australia (`AU`)

| ID (`platforms`) | Board | Tier 1 | How it runs |
|---|---|:---:|---|
| `seek` | [seek.com.au](https://seek.com.au) | yes | runs with `countries` |

## Austria (`AT`)

| ID (`platforms`) | Board | Tier 1 | How it runs |
|---|---|:---:|---|
| `ams-at` | [ams.at](https://ams.at) | yes | runs with `countries` |
| `karriere-at` | [karriere.at](https://karriere.at) | yes | runs with `countries` |
| `stepstone-at` | [stepstone.at](https://stepstone.at) | yes | runs with `countries` |
| `westjob-at` | [westjob.at](https://westjob.at) | no | `includeRegionalBoards`: `nearby` or `all`, or name it |

## Belgium (`BE`)

| ID (`platforms`) | Board | Tier 1 | How it runs |
|---|---|:---:|---|
| `forem-be` | [leforem.be](https://leforem.be) | yes | runs with `countries` |
| `vdab-be` | [vdab.be](https://vdab.be) | yes | runs with `countries` |

## Canada (`CA`)

| ID (`platforms`) | Board | Tier 1 | How it runs |
|---|---|:---:|---|
| `jobbank-ca` | [jobbank.gc.ca](https://jobbank.gc.ca) | yes | runs with `countries` |

## Chile (`CL`)

| ID (`platforms`) | Board | Tier 1 | How it runs |
|---|---|:---:|---|
| `chiletrabajos-cl` | [chiletrabajos.cl](https://chiletrabajos.cl) | no | name it, or `includeRegionalBoards`: `all` |

## Croatia (`HR`)

| ID (`platforms`) | Board | Tier 1 | How it runs |
|---|---|:---:|---|
| `mojposao-hr` | [mojposao.hr](https://mojposao.hr) | yes | runs with `countries` |

## Czech Republic (`CZ`)

| ID (`platforms`) | Board | Tier 1 | How it runs |
|---|---|:---:|---|
| `prace-cz` | [prace.cz](https://prace.cz) | yes | runs with `countries` |

## Denmark (`DK`)

| ID (`platforms`) | Board | Tier 1 | How it runs |
|---|---|:---:|---|
| `jobindex-dk` | [jobindex.dk](https://jobindex.dk) | yes | runs with `countries` |
| `techjob-dk` | [techjob.dk](https://techjob.dk) | no | name it, or `includeRegionalBoards`: `all` |

## France (`FR`)

| ID (`platforms`) | Board | Tier 1 | How it runs |
|---|---|:---:|---|
| `france-travail` | [francetravail.fr](https://francetravail.fr) | yes | runs with `countries` |
| `hellowork-fr` | [hellowork.com](https://hellowork.com) | yes | runs with `countries` |
| `welcome-to-the-jungle` | [welcometothejungle.com](https://welcometothejungle.com) | yes | runs with `countries` |

## Germany (`DE`)

| ID (`platforms`) | Board | Tier 1 | How it runs |
|---|---|:---:|---|
| `arbeitsagentur-de` | [arbeitsagentur.de](https://arbeitsagentur.de) | yes | runs with `countries` |
| `jobware-de` | [jobware.de](https://jobware.de) | yes | runs with `countries` |
| `meinestadt-de` | [meinestadt.de](https://meinestadt.de) | yes | runs with `countries` |
| `stellenanzeigen-de` | [stellenanzeigen.de](https://stellenanzeigen.de) | yes | runs with `countries` |
| `stepstone-de` | [stepstone.de](https://stepstone.de) | yes | runs with `countries` |
| `stellenmarkt-de` | [stellenmarkt.de](https://stellenmarkt.de) | no | name it, or `includeRegionalBoards`: `all` |
| `xing-de` | [xing.com](https://xing.com) | no | name it, or `includeRegionalBoards`: `all` |

## Ghana (`GH`)

| ID (`platforms`) | Board | Tier 1 | How it runs |
|---|---|:---:|---|
| `jobwebghana-gh` | [jobwebghana.com](https://jobwebghana.com) | no | name it, or `includeRegionalBoards`: `all` |

## Greece (`GR`)

| ID (`platforms`) | Board | Tier 1 | How it runs |
|---|---|:---:|---|
| `kariera-gr` | [kariera.gr](https://kariera.gr) | yes | runs with `countries` |

## Hungary (`HU`)

| ID (`platforms`) | Board | Tier 1 | How it runs |
|---|---|:---:|---|
| `profession-hu` | [profession.hu](https://profession.hu) | yes | runs with `countries` |

## India (`IN`)

| ID (`platforms`) | Board | Tier 1 | How it runs |
|---|---|:---:|---|
| `cutshort-in` | [cutshort.io](https://cutshort.io) | no | name it, or `includeRegionalBoards`: `all` |
| `foundit-in` | [foundit.in](https://foundit.in) | no | name it, or `includeRegionalBoards`: `all` |
| `naukri` | [naukri.com](https://naukri.com) | no | name it, or `includeRegionalBoards`: `all` |

## Ireland (`IE`)

| ID (`platforms`) | Board | Tier 1 | How it runs |
|---|---|:---:|---|
| `irishjobs-ie` | [irishjobs.ie](https://irishjobs.ie) | yes | runs with `countries` |

## Italy (`IT`)

| ID (`platforms`) | Board | Tier 1 | How it runs |
|---|---|:---:|---|
| `subito-it-jobs` | [subito.it](https://subito.it) | yes | runs with `countries` |

## Japan (`JP`)

| ID (`platforms`) | Board | Tier 1 | How it runs |
|---|---|:---:|---|
| `daijob-jp` | [daijob.com](https://daijob.com) | no | name it, or `includeRegionalBoards`: `all` |
| `green-japan-jp` | [green-japan.com](https://green-japan.com) | no | name it, or `includeRegionalBoards`: `all` |

## Netherlands (`NL`)

| ID (`platforms`) | Board | Tier 1 | How it runs |
|---|---|:---:|---|
| `nationale-vacaturebank-nl` | [nationalevacaturebank.nl](https://nationalevacaturebank.nl) | yes | runs with `countries` |
| `werk-nl` | [werk.nl](https://werk.nl) | yes | runs with `countries` |

## Nigeria (`NG`)

| ID (`platforms`) | Board | Tier 1 | How it runs |
|---|---|:---:|---|
| `hotnigerianjobs-ng` | [hotnigerianjobs.com](https://hotnigerianjobs.com) | no | name it, or `includeRegionalBoards`: `all` |

## Norway (`NO`)

| ID (`platforms`) | Board | Tier 1 | How it runs |
|---|---|:---:|---|
| `finn-no` | [finn.no](https://finn.no) | yes | runs with `countries` |
| `arbeidsplassen-no` | [arbeidsplassen.nav.no](https://arbeidsplassen.nav.no) | no | name it, or `includeRegionalBoards`: `all` |

## Philippines (`PH`)

| ID (`platforms`) | Board | Tier 1 | How it runs |
|---|---|:---:|---|
| `onlinejobs-ph` | [onlinejobs.ph](https://onlinejobs.ph) | no | name it, or `includeRegionalBoards`: `all` |

## Poland (`PL`)

| ID (`platforms`) | Board | Tier 1 | How it runs |
|---|---|:---:|---|
| `justjoinit` | [justjoin.it](https://justjoin.it) | yes | runs with `countries` |
| `nofluffjobs-eu` | [nofluffjobs.com](https://nofluffjobs.com) | yes | runs with `countries` |
| `pracuj-pl` | [pracuj.pl](https://pracuj.pl) | yes | runs with `countries` |
| `praca-gov-pl` | [praca.gov.pl](https://praca.gov.pl) | no | name it, or `includeRegionalBoards`: `all` |

## Portugal (`PT`)

| ID (`platforms`) | Board | Tier 1 | How it runs |
|---|---|:---:|---|
| `net-empregos-pt` | [net-empregos.com](https://net-empregos.com) | yes | runs with `countries` |
| `itjobs-pt` | [itjobs.pt](https://itjobs.pt) | no | name it, or `includeRegionalBoards`: `all` |

## Romania (`RO`)

| ID (`platforms`) | Board | Tier 1 | How it runs |
|---|---|:---:|---|
| `anofm-ro` | [anofm.ro](https://anofm.ro) | yes | runs with `countries` |
| `ejobs-ro` | [ejobs.ro](https://ejobs.ro) | yes | runs with `countries` |
| `hipo-ro` | [hipo.ro](https://hipo.ro) | no | name it, or `includeRegionalBoards`: `all` |

## Russia (`RU`)

| ID (`platforms`) | Board | Tier 1 | How it runs |
|---|---|:---:|---|
| `hh-ru` | [hh.ru](https://hh.ru) | yes | runs with `countries` |
| `trudvsem-ru` | [trudvsem.ru](https://trudvsem.ru) | yes | runs with `countries` |

## Slovakia (`SK`)

| ID (`platforms`) | Board | Tier 1 | How it runs |
|---|---|:---:|---|
| `profesia-sk` | [profesia.sk](https://profesia.sk) | yes | runs with `countries` |

## South Africa (`ZA`)

| ID (`platforms`) | Board | Tier 1 | How it runs |
|---|---|:---:|---|
| `jobmail-za` | [jobmail.co.za](https://jobmail.co.za) | no | name it, or `includeRegionalBoards`: `all` |

## South Korea (`KR`)

| ID (`platforms`) | Board | Tier 1 | How it runs |
|---|---|:---:|---|
| `jobkorea-kr` | [jobkorea.co.kr](https://jobkorea.co.kr) | no | name it, or `includeRegionalBoards`: `all` |

## Spain (`ES`)

| ID (`platforms`) | Board | Tier 1 | How it runs |
|---|---|:---:|---|
| `infojobs-es` | [infojobs.net](https://infojobs.net) | yes | runs with `countries` |
| `sepe-es` | [empleate.gob.es](https://empleate.gob.es) | yes | runs with `countries` |

## Sweden (`SE`)

| ID (`platforms`) | Board | Tier 1 | How it runs |
|---|---|:---:|---|
| `arbetsformedlingen-se` | [arbetsformedlingen.se](https://arbetsformedlingen.se) | yes | runs with `countries` |

## Switzerland (`CH`)

| ID (`platforms`) | Board | Tier 1 | How it runs |
|---|---|:---:|---|
| `arbeit-swiss` | [arbeit.swiss](https://arbeit.swiss) | yes | runs with `countries` |
| `jobs-ch` | [jobs.ch](https://jobs.ch) | yes | runs with `countries` |
| `jobscout24-ch` | [jobscout24.ch](https://jobscout24.ch) | yes | runs with `countries` |
| `alpha-topjobs-ch` | [alpha.ch](https://alpha.ch) | no | `includeRegionalBoards`: `nearby` or `all`, or name it |
| `carriera-ch` | [carriera.ch](https://carriera.ch) | no | `includeRegionalBoards`: `nearby` or `all`, or name it |
| `ge-ch-emploi` | [ge.ch](https://ge.ch) | no | `includeRegionalBoards`: `nearby` or `all`, or name it |
| `ictjobs-ch` | [ictjobs.ch](https://ictjobs.ch) | no | `includeRegionalBoards`: `nearby` or `all`, or name it |
| `jobbasel-ch` | [jobbasel.ch](https://jobbasel.ch) | no | `includeRegionalBoards`: `nearby` or `all`, or name it |
| `jobbern-ch` | [jobbern.ch](https://jobbern.ch) | no | `includeRegionalBoards`: `nearby` or `all`, or name it |
| `jobmittelland-ch` | [jobmittelland.ch](https://jobmittelland.ch) | no | `includeRegionalBoards`: `nearby` or `all`, or name it |
| `jobup-ch` | [jobup.ch](https://jobup.ch) | no | `includeRegionalBoards`: `nearby` or `all`, or name it |
| `jobzueri-ch` | [jobzueri.ch](https://jobzueri.ch) | no | `includeRegionalBoards`: `nearby` or `all`, or name it |
| `lavoro-cdt-ch` | [lavoro.cdt.ch](https://lavoro.cdt.ch) | no | `includeRegionalBoards`: `nearby` or `all`, or name it |
| `myjob-ch` | [myjob.ch](https://myjob.ch) | no | `includeRegionalBoards`: `nearby` or `all`, or name it |
| `nicejob-de` | [nicejob.de](https://nicejob.de) | no | name it, or `includeRegionalBoards`: `all` |
| `ostjob-ch` | [ostjob.ch](https://ostjob.ch) | no | `includeRegionalBoards`: `nearby` or `all`, or name it |
| `schaffu-ch` | [schaffu.ch](https://schaffu.ch) | no | `includeRegionalBoards`: `nearby` or `all`, or name it |
| `sozjobs-ch` | [sozjobs.ch](https://sozjobs.ch) | no | `includeRegionalBoards`: `nearby` or `all`, or name it |
| `swissdevjobs-ch` | [swissdevjobs.ch](https://swissdevjobs.ch) | no | `includeRegionalBoards`: `nearby` or `all`, or name it |
| `vd-ch-emploi` | [offres-emploi.vd.ch](https://offres-emploi.vd.ch) | no | `includeRegionalBoards`: `nearby` or `all`, or name it |
| `zentraljob-ch` | [zentraljob.ch](https://zentraljob.ch) | no | `includeRegionalBoards`: `nearby` or `all`, or name it |

## Taiwan (`TW`)

| ID (`platforms`) | Board | Tier 1 | How it runs |
|---|---|:---:|---|
| `cake-tw` | [cake.me](https://cake.me) | no | name it, or `includeRegionalBoards`: `all` |

## Thailand (`TH`)

| ID (`platforms`) | Board | Tier 1 | How it runs |
|---|---|:---:|---|
| `jobbkk-th` | [jobbkk.com](https://jobbkk.com) | no | name it, or `includeRegionalBoards`: `all` |
| `jobtopgun-th` | [jobtopgun.com](https://jobtopgun.com) | no | name it, or `includeRegionalBoards`: `all` |

## Tunisia (`TN`)

| ID (`platforms`) | Board | Tier 1 | How it runs |
|---|---|:---:|---|
| `tanitjobs-tn` | [tanitjobs.com](https://tanitjobs.com) | no | name it, or `includeRegionalBoards`: `all` |

## Ukraine (`UA`)

| ID (`platforms`) | Board | Tier 1 | How it runs |
|---|---|:---:|---|
| `dcz-gov-ua` | [dcz.gov.ua](https://dcz.gov.ua) | yes | runs with `countries` |
| `work-ua` | [work.ua](https://work.ua) | no | name it, or `includeRegionalBoards`: `all` |

## United Kingdom (`UK`)

| ID (`platforms`) | Board | Tier 1 | How it runs |
|---|---|:---:|---|
| `nhs-jobs` | [jobs.nhs.uk](https://jobs.nhs.uk) | yes | runs with `countries` |
| `reed-uk` | [reed.co.uk](https://reed.co.uk) | yes | runs with `countries` |
| `charityjob-uk` | [charityjob.co.uk](https://charityjob.co.uk) | no | name it, or `includeRegionalBoards`: `all` |
| `cwjobs-uk` | [cwjobs.co.uk](https://cwjobs.co.uk) | no | name it, or `includeRegionalBoards`: `all` |
| `escape-the-city` | [escapethecity.org](https://escapethecity.org) | no | name it, or `includeRegionalBoards`: `all` |
| `gaapweb-uk` | [gaapweb.com](https://gaapweb.com) | no | name it, or `includeRegionalBoards`: `all` |
| `hays-uk` | [hays.com](https://hays.com) | no | name it, or `includeRegionalBoards`: `all` |
| `jobs-ac-uk` | [jobs.ac.uk](https://jobs.ac.uk) | no | name it, or `includeRegionalBoards`: `all` |
| `jobserve-uk` | [jobserve.com](https://jobserve.com) | no | name it, or `includeRegionalBoards`: `all` |
| `milkround-uk` | [milkround.com](https://milkround.com) | no | name it, or `includeRegionalBoards`: `all` |
| `prospects-uk` | [prospects.ac.uk](https://prospects.ac.uk) | no | name it, or `includeRegionalBoards`: `all` |
| `targetjobs-uk` | [targetjobs.co.uk](https://targetjobs.co.uk) | no | name it, or `includeRegionalBoards`: `all` |
| `teaching-vacancies-uk` | [teaching-vacancies.service.gov.uk](https://teaching-vacancies.service.gov.uk) | no | name it, or `includeRegionalBoards`: `all` |
| `tes-uk` | [tes.com](https://tes.com) | no | name it, or `includeRegionalBoards`: `all` |
| `totaljobs-uk` | [totaljobs.com](https://totaljobs.com) | no | name it, or `includeRegionalBoards`: `all` |
| `totallylegal-uk` | [totallylegal.com](https://totallylegal.com) | no | name it, or `includeRegionalBoards`: `all` |

## United States (`US`)

| ID (`platforms`) | Board | Tier 1 | How it runs |
|---|---|:---:|---|
| `usajobs-us` | [usajobs.gov](https://usajobs.gov) | yes | runs with `countries` |
| `wellfound-us` | [wellfound.com](https://wellfound.com) | yes | runs with `countries` |
| `workatastartup-us` | [workatastartup.com](https://workatastartup.com) | yes | runs with `countries` |
| `biospace` | [jobs.biospace.com](https://jobs.biospace.com) | no | name it, or `includeRegionalBoards`: `all` |
| `chronicle-us` | [jobs.chronicle.com](https://jobs.chronicle.com) | no | name it, or `includeRegionalBoards`: `all` |
| `craigslist-jobs` | [craigslist.org](https://craigslist.org) | no | name it, or `includeRegionalBoards`: `all` |
| `dribbble-jobs` | [dribbble.com](https://dribbble.com) | no | name it, or `includeRegionalBoards`: `all` |
| `healthecareers-us` | [healthecareers.com](https://healthecareers.com) | no | name it, or `includeRegionalBoards`: `all` |
| `higheredjobs` | [higheredjobs.com](https://higheredjobs.com) | no | name it, or `includeRegionalBoards`: `all` |
| `insidehighered-us` | [careers.insidehighered.com](https://careers.insidehighered.com) | no | name it, or `includeRegionalBoards`: `all` |
| `levels-fyi-us` | [levels.fyi](https://levels.fyi) | no | name it, or `includeRegionalBoards`: `all` |
| `nejm-careercenter-us` | [nejmcareercenter.org](https://nejmcareercenter.org) | no | name it, or `includeRegionalBoards`: `all` |
| `rigzone-us` | [rigzone.com](https://rigzone.com) | no | name it, or `includeRegionalBoards`: `all` |
| `snagajob-us` | [snagajob.com](https://snagajob.com) | no | name it, or `includeRegionalBoards`: `all` |
| `statejobsny-us` | [statejobs.ny.gov](https://statejobs.ny.gov) | no | name it, or `includeRegionalBoards`: `all` |
| `topschooljobs-us` | [topschooljobs.org](https://topschooljobs.org) | no | name it, or `includeRegionalBoards`: `all` |
| `wayup-us` | [wayup.com](https://wayup.com) | no | name it, or `includeRegionalBoards`: `all` |

## International

| ID (`platforms`) | Board | Tier 1 | How it runs |
|---|---|:---:|---|
| `glassdoor` | [glassdoor.com](https://glassdoor.com) | every country | added for every country in `countries` (`includeGlobalBoards`, on by default) |
| `indeed` | [indeed.com](https://indeed.com) | every country | added for every country in `countries` (`includeGlobalBoards`, on by default) |
| `linkedin` | [linkedin.com](https://linkedin.com) | every country | added for every country in `countries` (`includeGlobalBoards`, on by default) |
| `computrabajo` | [computrabajo.com](https://computrabajo.com) | no | name it in `platforms` |
| `efinancialcareers` | [efinancialcareers.com](https://efinancialcareers.com) | no | name it in `platforms` |
| `euraxess` | [euraxess.ec.europa.eu](https://euraxess.ec.europa.eu) | no | name it in `platforms` |
| `idealist` | [idealist.org](https://idealist.org) | no | name it in `platforms` |
| `jobrapido` | [jobrapido.com](https://jobrapido.com) | no | name it in `platforms` |
| `jobteaser` | [jobteaser.com](https://jobteaser.com) | no | name it in `platforms` |
| `michaelpage-intl` | [michaelpage.com](https://michaelpage.com) | no | name it in `platforms` |
| `ycombinator` | [ycombinator.com](https://ycombinator.com) | no | name it in `platforms` |

## Remote

| ID (`platforms`) | Board | Tier 1 | How it runs |
|---|---|:---:|---|
| `builtin` | [builtin.com](https://builtin.com) | no | name it in `platforms` |
| `cryptojobslist` | [cryptojobslist.com](https://cryptojobslist.com) | no | name it in `platforms` |
| `dice` | [dice.com](https://dice.com) | no | name it in `platforms` |
| `e-fellows` | [e-fellows.net](https://e-fellows.net) | no | name it in `platforms` |
| `jobgether` | [jobgether.com](https://jobgether.com) | no | name it in `platforms` |
| `jobspresso` | [jobspresso.co](https://jobspresso.co) | no | name it in `platforms` |
| `remoteok` | [remoteok.com](https://remoteok.com) | no | name it in `platforms` |
| `remotive` | [remotive.com](https://remotive.com) | no | name it in `platforms` |
| `web3career` | [web3.career](https://web3.career) | no | name it in `platforms` |
| `weworkremotely` | [weworkremotely.com](https://weworkremotely.com) | no | name it in `platforms` |

## Middle East

| ID (`platforms`) | Board | Tier 1 | How it runs |
|---|---|:---:|---|
| `bayt-me` | [bayt.com](https://bayt.com) | no | name it in `platforms` |

## Company career sites

job-feed reads company career pages too. Two inputs:
- `companyUrls`: any careers page, one per company. A page on a known job system goes to `career-site-jobs` (about $0.001 per job); any other page goes to the website extractor (an AI reads the page; about $0.012 per job plus $0.01 per company).
- `careerSites`: pages whose job system you already know, as `{"url": "...", "ats": "..."}`. This skips detection.

**`ats` values for `careerSites`:** `adp`, `ashby`, `avature`, `bamboohr`, `brassring`, `comeet`, `eightfold`, `greenhouse`, `icims`, `jazzhr`, `join`, `lever`, `oracle_recruiting`, `personio`, `phenom`, `pinpoint`, `recruitee`, `rippling`, `smartrecruiters`, `successfactors_rmk`, `talentbrew`, `taleo`, `teamtailor`, `workable`, `workday`.

**Job systems detected from `companyUrls`** (41): Abacus Job Portal, Abacus Umantis, ADP, Ashby, Avature, B-ITE, BambooHR, Brassring, Comeet, d.vinci, Dualoo, Eightfold, Greenhouse, iCIMS, iCIMS Jibe, JazzHR, Jobalino, JOIN, Lever, Onlyfy (by XING), Oracle Recruiting Cloud, Ostendis, Personio, Phenom, Pinpoint, Prospective, publicjobs.ch, Recruitee, Refline, Rexx Systems, Rippling, SAP SuccessFactors (classic career portal), SmartRecruiters, Softgarden, Solique, SuccessFactors, TalentBrew (Radancy), Taleo, Teamtailor, Workable, Workday.

### Tested examples (job systems, 2026-11-26)

| Company | Job system | `companyUrls` entry | `careerSites` entry | Note |
|---|---|---|---|---|
| Scandit | Greenhouse | `https://boards.greenhouse.io/scandit` | `{"url": "https://boards.greenhouse.io/scandit", "ats": "greenhouse"}` |  |
| ANYbotics | Lever | `https://jobs.lever.co/anybotics` | `{"url": "https://jobs.lever.co/anybotics", "ats": "lever"}` |  |
| Accenture | Workday | `https://accenture.wd103.myworkdayjobs.com/AccentureCareers` | `{"url": "https://accenture.wd103.myworkdayjobs.com/AccentureCareers", "ats": "workday"}` |  |
| Avaloq | SmartRecruiters | `https://jobs.smartrecruiters.com/Avaloq1` | `{"url": "https://jobs.smartrecruiters.com/Avaloq1", "ats": "smartrecruiters"}` |  |
| Axpo | Teamtailor | `https://axpogroup.teamtailor.com` | `{"url": "https://axpogroup.teamtailor.com", "ats": "teamtailor"}` |  |
| Unilabs | Workable | `https://apply.workable.com/unilabs` | `{"url": "https://apply.workable.com/unilabs", "ats": "workable"}` |  |
| Bachem | SAP SuccessFactors | `https://careers.bachem.com` | `{"url": "https://careers.bachem.com", "ats": "successfactors_rmk"}` | As a `companyUrls` entry the first run reads it with the website extractor and lists the job system in `next_run_input`; use `careerSites` from then on. |

### Tested examples (company websites, website extractor, 2026-11-26)

| Company | `companyUrls` entry | Note |
|---|---|---|
| V-ZUG | `https://www.vzug.com/ch/de/jobs` | job-feed found the Umantis job system behind this page and lists it in `next_run_input.careerSites`. |
| BÜHLMANN Laboratories | `https://www.buhlmannlabs.ch/about-us/careers/` |  |
| Interlabor Belp | `https://interlabor.ch/offene-stellen` |  |
| Enerprice | `https://www.enerprice.ch/jobs/` |  |

Website pages cost about ten times more per job than a known job system. When job-feed finds a job system behind a website, the run's OUTPUT record lists it in `next_run_input.careerSites`: copy that into `careerSites` for the next runs.

## Company directory

`companyList` picks employers from job-feed's built-in directory (about 1,100 employers, almost all in Switzerland, a few in Germany) by region, industry and headcount, so you need no URLs:

```json
{"companyList": {"regions": ["ch-de"], "industries": ["biotech"], "limit": 20}, "maxResultsPerCompany": 10}
```
