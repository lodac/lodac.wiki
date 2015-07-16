=== 和名を入れるとNCBI Taxon IDを返す ===

<pre>
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
PREFIX species: <http://lod.ac/ns/species#>

SELECT DISTINCT ?num
WHERE {
    ?sname rdfs:label "アゲハチョウ科"@ja .
    ?sname species:hasNCBITaxonomyID ?num .
}

</pre>

=== 種の学名(Papilio xuthus)を入れると属のNCBI Taxon IDを返す ===


<pre>
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
PREFIX species: <http://lod.ac/ns/species#>
SELECT *
WHERE {
  <http://lod.ac/species/Papilio_xuthus> species:hasSuperTaxon ?o .
  ?o species:hasTaxonRank <http://lod.ac/species/Genus> .
  ?o species:hasNCBITaxonomyID ?num .
  optional {
  	?o species:commonName ?name .
}
}
LIMIT 200
</pre>

=== 種の学名(Papilio xuthus)を入れるとそのFamily（科）に属するタクソンのNCBI Taxon IDを返す ===

<pre>
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
PREFIX species: <http://lod.ac/ns/species#>
SELECT DISTINCT ?label ?num
WHERE {
  <http://lod.ac/species/Papilio_xuthus> species:hasSuperTaxon ?o .
  ?o species:hasTaxonRank <http://lod.ac/species/Family> .
  ?o2 species:hasSuperTaxon ?o .
  ?o2 species:hasTaxonRank ?rank .
   ?o2 species:hasNCBITaxonomyID ?num .
  ?o2 rdfs:label ?label .
}
LIMIT 200
</pre>


=== カサゴケ科の学名(Bryaceae)を入れるとそのFamily（科）に属するタクソンのNCBI Taxon IDを返す ===
<pre>
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
PREFIX species: <http://lod.ac/ns/species#>
SELECT DISTINCT ?label ?num ?rank
WHERE {
  ?o2 species:hasSuperTaxon <http://lod.ac/species/Bryaceae> .
  ?o2 species:hasTaxonRank ?rank .
   ?o2 species:hasNCBITaxonomyID ?num .
  ?o2 rdfs:label ?label .
}
LIMIT 200
</pre>


=== NCBIのIDを入れるとその上位タクソンを返す ===
<pre>
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
PREFIX species: <http://lod.ac/ns/species#>
SELECT *
WHERE {
  <http://lod.ac/ncbi/66420> rdfs:label ?scientificname ;
  species:hasSuperTaxon ?parent .
  ?parent rdfs:label ?parentname.
}
LIMIT 200
</pre>

=== NCBIのIDからひとつ上のタクソンを返す（ひとつ上の階層を決め打ち） ===
<pre>
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
PREFIX species: <http://lod.ac/ns/species#>
SELECT * 
WHERE {
  <http://lod.ac/ncbi/66420> rdfs:label ?scientificname ;
    species:hasSuperTaxon ?parent .
  ?parent rdfs:label ?parentname ;
    species:hasTaxonRank <http://lod.ac/species/Family> .
}
LIMIT 200
</pre>

=== NCBI由来に限って、上位タクソンを探す ===

<pre>
PREFIX species: <http://lod.ac/ns/species#>
SELECT *
WHERE {
graph <http://lod.ac/bdls/provenance/102>
{
  <http://lod.ac/ncbi/76193> species:hasSuperTaxon ?o .
  ?o species:hasTaxonRank ?r .
}
}
LIMIT 1000
</pre>

=== NCBI由来に限って、自分の属する属genusタクソンのNCBI taxon idを返す ===
NCBI由来でないものがはいるとおかしなことがおこるので。

<pre>
PREFIX species: <http://lod.ac/ns/species#>
SELECT distinct ?num
WHERE {
graph <http://lod.ac/bdls/provenance/102> {
  <http://lod.ac/ncbi/76193> species:hasSuperTaxon ?o .
  
  ?o species:hasTaxonRank <http://lod.ac/species/Genus> .
}
?o species:hasNCBITaxonomyID ?num .

  }

LIMIT 1000
</pre>
