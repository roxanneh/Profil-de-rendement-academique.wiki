Afin de lier un nouveau drilldown, ou de mettre à jour un drilldown existant, il s'agit de modifier les champs dans l'onglet "`Hyperlink`" dans le panneau des propriétés. <br/>
 * Le `Link target`devrait être réglé à "`Blank`" afin que le drilldown ouvre dans un nouvel onglet au lieu de sur l'onglet courrant. <br/>
 * Le `Link type`devait être réglé à "`Report execution`" <br/>
 * D'après des tests locaux, le "`Hyperlink when expression`" ne semble pas fonctionner correctement. <br/>
 * Le "`Hyperlink tooltip expression`" peut être modifié
 * Les "`Parameters`" sont nécessaires pour lier le rapport drilldown.
     * Il faut, dans le moindre, avoir un paramètre "`_report`", qui mène au path du drilldown sur le serveur. Exemple : `_report := repo:/Ressources_CSCFN/Drilldowns/Profil_academique/competence_drilldown_ele`
     * De plus, il faut un paramètre pour chaque variable dans la requête. Par exemple, si la requête prend un numéro d'étudiant, un paramètre devrait être fourni avec le nom exact du paramètre, tel qu'il parait dans le rapport JasperSoft Studio.

![reportexecution_properties](http://s22.postimg.org/6as05h635/reportexecution_properties.png)

***
Les rapports suivants contiennent un ou plusieurs drilldowns: <br/>
 * ALS, sur un "oui":
     * `details_alf.jrxml`
 * Assiduité élémentaire :  <br/>
     * `SCHOOL_YEAR -> assiduite_annee_ele.jrxml` <br/>
     * `L_MEASURE -> ret_drilldown.jrxml` <br/>
     * `A_MEASURE -> assiduite_drilldown.jrxml` <br/>
 * Assiduité secondaire :  <br/>
     * `SCHOOL_YEAR -> assiduite_annee_sec.jrxml` <br/>
     * `L_MEASURE -> ret_sec_drilldown.jrxml` <br/>
     * `A_MEASURE -> assiduite_sec_drilldown.jrxml` <br/>
 * Moyenne des compétences à l'élémentaire : <br/>
     * `STRAND_DESCRIPTION -> competence_drilldown_ele.jrxml`<br/>
 * Rendement à l'élémentaire - littératie, numératie <br/>
     * `Cliquez ici pour... -> rndment_ele_crosstab.jrxml` <br/>
 * Rendement à l'élémentaire - Habiletés et habitudes de travail <br/>
     * `Cliquez ici pour... -> hh_horizontal.jrxml` <br/>
 * Moyenne des compétences au secondaire : <br/>
     * `E_CODECOURS -> competence_drilldown_sec.jrxml`<br/>
<br/>