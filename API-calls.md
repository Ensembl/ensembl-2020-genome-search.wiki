**Genome search**
----
  The Genome search endpoint is used to search for genomes with their common name/scientific name/assembly name matching a given string.

* **URL**

  /api/genome_search/

* **Method:**

  `GET`
  
*  **Query Params**

   **Required:**
 
   `query=<string>` <_String to match genome_>

   **Optional:**
 
   `division=<string>` <_Filter the matches to a particular division. Limit it to one of < EnsemblMetazoa | EnsemblBacteria | EnsemblPlants | EnsemblFungi | EnsemblProtists | EnsemblVertebrates >_>

   `limit=<number>` <_Limit the number of search hits_>

   `exclude=<string>` <_Exclude a genome(Identified by genome_id) from the search hits_>

* **Sample Call:**

  /api/genome_search?query=mus&limit=2&exclude=mus_caroli_GCA_900094665_2

* **Success Response:**

  * **Code:** 200 <br />
    **Content:** `{
"genome_matches": [
[
{
"assembly_name": "A_J_v1",
"common_name": "Mouse A/J",
"genome_id": "mus_musculus_aj_GCA_001624215_1",
"matched_substrings": [
{
"length": 3,
"match": "scientific_name",
"offset": 0
},
{
"length": 3,
"match": "scientific_name",
"offset": 4
}
],
"reference_genome_id": "mus_musculus_aj",
"scientific_name": "Mus musculus"
},
{
"assembly_name": "129S1_SvImJ_v1",
"common_name": "Mouse 129S1/SvImJ",
"genome_id": "mus_musculus_129s1svimj_GCA_001624185_1",
"matched_substrings": [
{
"length": 3,
"match": "scientific_name",
"offset": 0
},
{
"length": 3,
"match": "scientific_name",
"offset": 4
}
],
"reference_genome_id": "mus_musculus_129s1svimj",
"scientific_name": "Mus musculus"
}
]
],
"total_hits": 37
}`

**Popular species**
----
  Returns a list of popular genomes in the order of their popularity.

* **URL**

  /api/popular_genomes/

* **Method:**

  `GET`
  
*  **Query Params**

   **Required:**
 
   None

   **Optional:**
 
   None

* **Sample Call:**

  /api/popular_genomes/

* **Success Response:**

  * **Code:** 200 <br />
    **Content:** `{
"popular_species": [
{
"assembly_name": "GRCh38.p12",
"common_name": "Human",
"division_ids": [
"EnsemblVertebrates"
],
"genome_id": "homo_sapiens_GCA_000001405_27",
"image": "http://193.62.55.91:30414/static/genome_images/homo_sapiens_GCA_000001405_27.svg",
"is_available": true,
"popular_order": 0,
"reference_genome_id": null,
"scientific_name": "Homo sapiens"
},
{
"assembly_name": "GRCm38.p6",
"common_name": "Mouse",
"division_ids": [
"EnsemblVertebrates"
],
"genome_id": "mus_musculus_GCA_000001635_8",
"image": "http://193.62.55.91:30414/static/genome_images/mus_musculus_GCA_000001635_8.svg",
"is_available": false,
"popular_order": 1,
"reference_genome_id": "mus_musculus",
"scientific_name": "Mus musculus"
}
]
}`

**Alternative assemblies**
----
  Returns list of alternative assemblies available for a given assembly of a species. For example, it returns GRCh37 assembly info when searched for an alternative assembly of GRCh38.

* **URL**

  /api/alternative_assemblies/

* **Method:**

  `GET`
  
*  **Query Params**

   **Required:**
 
   `genome_id=<string>`

   **Optional:**
 
   None

* **Sample Call:**

  /api/alternative_assemblies?genome_id=homo_sapiens_GCA_000001405_27

* **Success Response:**

  * **Code:** 200 <br />
    **Content:** `{
"alternative_assemblies": [
{
"assembly_name": "GRCh37.p13",
"genome_id": "homo_sapiens_GCA_000001405_14"
}
]
}`

**Genome information**
----
  Returns all the information available for a particular genome(s). The response includes information about its assembly, alternative assemblies(if any), its different names(common name/scientific name for now), Ensembl division it belongs to, example features(gene and region for now) of this genome, etc.

* **URL**

  /api/genome/info

* **Method:**

  `GET`
  
*  **Query Params**

   **Required:**
 
   `genome_id=<list>` 

   **Optional:**
 
   None

* **Sample Call:**

  /api/genome/info?genome_id=triticum_aestivum_GCA_900519105_1&genome_id=homo_sapiens_GCA_000001405_27

* **Success Response:**

  * **Code:** 200 <br />
    **Content:** `{
"genome_info": [
{
"alternative_assemblies": null,
"assembly_accession": "GCA_900519105.1",
"assembly_name": "IWGSC",
"common_name": "Triticum aestivum",
"division": [
"EnsemblPlants"
],
"example_objects": [
"triticum_aestivum_GCA_900519105_1:gene:TraesCS3D02G273600",
"triticum_aestivum_GCA_900519105_1:region:3D:2585940-2634711"
],
"genome_id": "triticum_aestivum_GCA_900519105_1",
"is_available": true,
"is_popular": true,
"is_strain": true,
"popular_order": 2,
"production_name": "triticum_aestivum",
"reference_genome_id": "triticum_aestivum",
"scientific_name": "Triticum aestivum"
},
{
"alternative_assemblies": [
"homo_sapiens_GCA_000001405_14"
],
"assembly_accession": "GCA_000001405.27",
"assembly_name": "GRCh38.p12",
"common_name": "Human",
"division": [
"EnsemblVertebrates"
],
"example_objects": [
"homo_sapiens_GCA_000001405_27:gene:ENSG00000139618",
"homo_sapiens_GCA_000001405_27:region:17:63992802-64038237"
],
"genome_id": "homo_sapiens_GCA_000001405_27",
"is_available": true,
"is_popular": true,
"is_strain": false,
"popular_order": 0,
"production_name": "homo_sapiens",
"reference_genome_id": null,
"scientific_name": "Homo sapiens"
}
]
}`