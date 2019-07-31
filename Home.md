**Genome Search**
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