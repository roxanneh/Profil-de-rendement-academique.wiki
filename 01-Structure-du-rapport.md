Le rapport est organisé en trois sections majeurs: 
* Le **rapport principal**, `profil_rapport_main`, qui contient l'information démographique de l'élève ainsi que le corps du rapport
* Les **subreports**, qui peuplent le rapport principal
* Les **drilldowns**, qui sont accessibles seulement lors du visionnement du rapport sur l'interface JasperReports Server, comme hyperliens sur leur données parentes. 

***
Le rapport principal fait référence aux subreports par leur nom (il assume qu'ils sont dans le même directory sur JasperSoft Studio, et ils sont chargés ensemble comme un `Report Unit` sur JasperReport Server), donc il ne devrait pas avoir trop de travail relié à leur fonctionnement. <br/>
Les drilldowns, par contre, doivent être chargés sur JasperReports Server, et référés par leur lien de navigation (exemple: `\CSCFN\Rapports\Drilldowns\Assiduité`) dans le rapport parent. Par exemple, si mon rapport "Assiduité" contient un drilldown vers "Assiduité_drilldown", il faut spécifier le lieu du rapport (sur le serveur), ainsi que l'identifiant des paramètres nécessaire (au besoin). Le nom du paramètre doit être `_report`. Pour plus d'information au sujet du fonctionnement des drilldowns, référez-vous à la section [02c Drilldowns](https://github.com/roxanneh/Profil-de-rendement-academique/wiki/02c-Drilldowns).<br/>

![reportexecution](http://s28.postimg.org/697gh858t/reportexecution.png)<br/><br/>
![reportexecution_properties](http://s22.postimg.org/6as05h635/reportexecution_properties.png)<br/>
