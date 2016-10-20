## Public SPARQL Endpoint
There is a public SPARQL endpoint over the SE-GPS data set at [http://aseg.encs.concordia.ca/virtuoso/sparql](http://aseg.encs.concordia.ca/virtuoso/sparql). The endpoint is provided using OpenLink Virtuoso as both the back-end database engine and the HTTP/SPARQL server. There is a list of all SE-GPS data sets that are currently loaded into the SPARQL endpoint. 

***

## Sample Queries
All queries listed below begin wit the following prefixes:
    
```sparql
DEFINE input:inference 'svaf-rule-sets'
PREFIX owl: <http://www.w3.org/2002/07/owl#>
PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
PREFIX main: <http://se-on.org/ontologies/general/2012/02/main.owl#>
PREFIX meas: <http://se-on.org/ontologies/general/2012/02/measurement.owl#>
PREFIX build: <http://aseg.cs.concordia.ca/segps/ontologies/domain-specific/2015/02/build.owl#>
PREFIX sevont: <http://aseg.cs.concordia.ca/segps/ontologies/domain-specific/2015/02/securityDBs.owl#>
PREFIX code: <http://se-on.org/ontologies/domain-specific/2012/02/code.owl#>
```

#### Get vulnerability information from SEVONT
```sparql
SELECT *
FROM <http://svaf-data.com>
WHERE{
   ?p a sevont:AffectedRelease.
   ?vuln sevont:affectRelease ?p.
   ?vuln sevont:hasVulnerabilityId ?vulnID.
   ?vuln sevont:hasSeverity ?severity.
   ?vuln sevont:hasPublishedDate ?date.  
}
```

#### Get project dependency information from SBSON
##### 1. Direct Dependency information ('depP' dependsOn 'p').
```sparql
SELECT ?p ?depP
FROM <http://svaf-data.com>
WHERE
{
   ?p a build:BuildRelease.
   ?link build:hasDependantLink ?depP.
   ?link build:hasDependencyLink ?p.
   ?link build:hasDependencyType "jar". 
}
```
##### 2. Transitive Dependency information based on the following SWRL rule
```swrl
SWRL Rule
DependencyLink(?link) ^ BuildRelease(?p1) ^ BuildRelease(?p2) ^ hasDependancyLink(?link, ?p) ^ hasDependantLink(?link, ?p2) => dependsOn(p2,p1).
```
```sparql
SELECT ?p ?depP
FROM <http://svaf-data.com>
WHERE{
   ?p a build:BuildRelease.
   ?depP a build:BuildRelease.
   ?depP main:dependsOn+ ?p. 
}
```

#### Get SBSON and SEVONT same-As individuals
```sparql
SELECT ?p1 ?p2 ?simMeasure
FROM <http://svaf-data.com>
WHERE{
   ?simMeasure a meas:SimilarityMeasure.
   ?simMeasure meas:measuresThing ?p1.
   ?simMeasure meas:measuresThing ?p2.
   ?p2 a sevont:AffectedRelease.
   ?vuln sevont:affectRelease ?p2.
   ?p1 a build:BuildRelease.
   ?simMeasure meas:hasMeasureValue ?value.
   #Filter if you want to use a specific similarity treshold in the range [0..1]
   FILTER ( xsd:double(?value) >= 0.2 ). 
}
```

#### Get project code information
```sparql
SELECT distinct *
FROM <http://svaf-data.com>
WHERE{
   ?p a build:buildRelease.
   ?p main:containsFile ?file.
   ?file code:containsCodeEntity ?entity.
   ?entity code:hasCodeIdentifier codeID.
   ?entity code:isDeclaredMethodOf ?class.
   ?class code:hasCodeIdentifier classID.
}
```