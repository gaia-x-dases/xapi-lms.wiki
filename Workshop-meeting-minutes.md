# Workshop 4 - 2022-12-09

## Attendees

- Quitterie LUCAS (FUN)
- Sergio Simonian (FUN/Université Cote d'Azur)
- Wilfried Baradat (FUN) 
- Azim Roussanaly (LORIA)
- Madjid Sadallah (IMT Atlantique)
- Samuel Imbert (Profenpoche)
- Matthieu Massé (Edtake)
- Matt Sonnati (Inokufu)
- Sébastien Fraysse
- Victorien Flon-Beulin (MySG)
- Vincent Escudé (Profenpoche)

## Agenda

:globe_with_meridians: [Github's repository presentation](https://github.com/gaia-x-dases/common-profile)

:globe_with_meridians: [ADLNET server presentation](https://profiles.adlnet.gov/organization/e8c5169e-3b55-45e5-a03f-8ec20f4db1a0)

:factory: Profile redaction process

:writing_hand: Profiles in development
        
## Discussions

### ADLNET server presentation

It is recommended to use the schema domain name for definition of new concepts IRI

```
http://schema.dases.eu/xapi/profile/NOM_DU_PROFILE/extension/NOM_DU_CONCEPT)
```

For example, see the concepts defined in the [DASES Common Profile](http://schema.dases.eu/xapi/profile/common)

### Profiles in development

Forum and virtual classrooms profiles are being developed. 

Sébastien Fraysse: [as an example for the forum, 3 xAPI traces modeled as part of the creation of a Moodle plugin](https://doc.xapi.fr/profiles/moodle/events_forum)

### Profile redaction process

Azim Roussanaly:
- proposes a two-step approach: recipe elaboration (statement example) then profile definition
- xAPI are applicable to other activities, not only educational. The verbs define the field of application

Feedback process on xAPI profile: [declare issues on Github repository](https://github.com/gaia-x-dases/common-profile/issues)

Quitterie : the profile redaction process will be documented on the Github repo wiki tool

Matt : Document also IRI definition schema on the wiki

### Github's repository presentation

Sébastien :
    - ajouter sur github des repo pour chaque xAPI profile du groupe de travail
    - utiliser les issues de github

### Other discussions

#### Communication tool

[Slack Prometheus Skills and Education instance](https://join.slack.com/t/prometheusski-vic8737/shared_invite/zt-1lc2k1q1v-Rx3vv97U9NjfKNKSXsA99A) for informal discussion rather than mails

The `#xapi-profile` channel is dedicated to this working group.

#### Profenpoche use of xAPI  (Samuel Imbert) 

- What about the conversion of trace datasets with a proprietary profile to the common profile?
- Beware of the barrier to data sharing => how to facilitate/automate data conversion
- Data cleaning/anonymization functionality to facilitate sharing

#### Edtake use of xAPI (Matthieu Massé)

Is it possible to use xAPI profiles to track pedagogical conception activities? 

Track feedback from trainers/educational designers on the selection of learning objects according to its constraints, educational objectives, etc.

## Conclusion

:date: Next meeting planned in January with a framadate

:memo: (Quitterie) Write profile definition process on Github wiki (include the use of schema for IRI concepts definition)

:speech_balloon: (Quitterie) Investigate for discussion tool on Github

# Workshop 3 - 2022-10-04

## Attendees

* Claudio Cimelli
* Sébastien Fraysse
* Jean-Marie Gilliot
* Chahrazed Labba
* Vincent Le gloahec
* Quitterie Lucas
* Julien Maupetit
* Azim Roussanaly
* Sergio Simonian
* Matt Sonnati

## Previous actions

* Learning analytics infrastructure
* xAPI profiles draft
* Navigation events
* Enrollment
* Open edX Data Working group
* ADLnet profiles server working group
=> viser la mise en commun

Accélerer sur ce WG pour ne pas être dépassé par edx qui ne reviendra pas en arrière
Est-ce un soucis d'avoir un anglophone d'edx qui nous rejoint ?

Azim: hiérarchiser le travail de création des profils xAPI (conception et écriture des profils xAPI) => structurer le travail des workshops en fonction 

## News

* Moodle xAPI profile Working group ?

    Il faut regarder le programme des Moodle Moot pour savoir si cela bouge côté xAPI / traces en général

    Le logstore reste la référence et le plugin de Sébastien (Trax) restent la référence

* MOOC AI4T : analyse de traces venant de plusieurs LMS (Moodle + Open edX)

* LRS news
- Inokufu (serverless architecture)
- YetAnalytics tools (Commande ADL) - total learning architecture de ADL et YAT développe des outils autour

* Ralph (LA toolbox FUN) - LRS minimaliste - va être mis en ligne pour test en mode SAAS

* TLA (S. Fraysse)
    - https://www.adlnet.gov/projects/tla/
    - https://www.yetanalytics.com/news/new-open-source-capabilities-for-the-total-learning-architecture
    - https://www.youtube.com/watch?v=oH32HI-nxW0
    - https://www.learningdata.fr/tla-en-bref/
    - Profil TLA (sur le serveur ADLnet) https://profiles.adlnet.gov/profile/2894871a-da56-413a-86c8-9641e3b1e692
    - Master Object Model sur github https://github.com/adlnet/MasterObjectModel/blob/master/MOM_Spec.md 
    - Ne doit on pas migrer maintenant sur la categorisation de traces selon TLA ? (Sans oublier les "noisy" events qui permettent de réaliser une analyse plus fine).

* Traces d'apprentissage en AR/VR (Thierry KOSCIELNIAK, CNAM)
* Une nouvelle version majeure de TraxLRS va sortir sous peu. Elle va partir en test chez les sponsors (le LORIA entre autres) !


## Actions

* Mettre en place une cartographie (ontologie ?) des verbes que l'on pourrait utiliser
* Séparation workshop (hands-on) pour définir des profiles des sessions plus généralistes autour des learning analytics
* Open Source LRS benchmark tool
    - Generic testing (ab or alike)
        - tester l'empreinte écologique 
        - tester l'intégration avec outils avals
    - Locust https://locust.io/
    - DATASIM https://cljdoc.org/d/com.yetanalytics/datasim/0.1.11/doc/readme


## Tools and communication

* Slack with a free account for non-profit organization
* GitHub organization: https://github.com/gaia-x-dases/common-profile
* Roadmap (GitHub projects)
* Public documentation: https://gaia-x-dases.github.io/common-profile
* ADLNet xAPI profiles server https://profiles.adlnet.gov/organization/e8c5169e-3b55-45e5-a03f-8ec20f4db1a0
* Fonctionnement asynchrone avec GitHub reviews après design dans l'interface d'ADLNet ?


## Roadmap (proposal)

### xAPI profiles

* Finalisation des événements d'enrollment / unenrollment 👉 Date ?
* Quizz (problem check / learner assessment) 👉 Date ?
* AR/VR 👉 Date ?

### LRS Benchmark tool

* LBT (LRS Benchmak Tool) : https://github.com/orgs/gaia-x-dases/lbt  (privé semble-t-il // il n'est pas encore en ligne !)
  - 👉 Date? 
  - Des volontaires ?
    - Sébastien Fraysse (si autorisé :) pour aider à définir le protocole)


## Inscrivez vous !

### Workshop xAPI profiles (1h bi-mensuel / hebdo ?)

* Quitterie Lucas
* Julien Maupetit
* Sergio Simonian
* Azim Roussanaly
* Chahrazed Labba
* Jean-Marie - je regarde si quelqu'un peut être intéressé de mon coté
* Claudio Cimelli - je regarde si quelqu'un peut être intéréssé
* Sébastien Fraysse
* Matt Sonnati
* Vincent Le gloahec

### LRS Benchmark

* Quitterie Lucas
* Julien Maupetit
* Sébastien Fraysse
* Matt Sonnati
* Vincent Le gloahec

### Actualité traces

* Quitterie Lucas
* Julien Maupetit
* Sergio Simonian
* Jean-Marie Gilliot 
* Claudio Cimelli 
* Sébastien Fraysse
* Azim Roussanaly
* Vincent Le gloahec