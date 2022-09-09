Project 1: Use BigQuery to search MicroBIGG-E and Isolates data
===============================================================

[BigQuery](https://cloud.google.com/bigquery/) is a distributed SQL-based database where NCBI Pathogen Detection provides direct access to the data behind the [Pathogen Detection Isolates Browser](https://www.ncbi.nlm.nih.gov/pathogens/isolates/) and [MicroBIGG-E](https://www.ncbi.nlm.nih.gov/pathogens/microbigge/). We have more details in the documentation for [Isolates Browser data at Google Cloud Platform](https://www.ncbi.nlm.nih.gov/pathogens/docs/isolates_gcp/) and [MicroBIGG-E data at Google Cloud Platform](https://www.ncbi.nlm.nih.gov/pathogens/docs/microbigge_gcp/).

For this project we will use the [BigQuery console](https://console.cloud.google.com/bigquery?project=ncbi-asm-ngs-workshop) to run queries and examine output, in [Project 2](Project-2) we'll use the [`bq` command-line tool](link dead for now) __FIX LINK__ which is another way of querying the BigQuery database. 

Note that BigQuery charges by amount of data processed, so under normal (non-workshop) circumstances you will be responsible for covering any charges for data access using BigQuery. Google provides for 1 Tb of free processing per month and for most purposes that should be more than enough. Even if you were over that limit a full table scan of our largest MicroBIGG-E table should cost under $2.00, and the queries shown below will cost well under that.

# Background

## Isolates Browser
The Pathogen Detection Isolates Browser is a table-based view of the over 1,000,000 isolate genomes in the Pathogen Detection system. In this view every row is an isolate and every column information about that isolate either provided by the submitter or calculated by the NCBI Pathogen Detection System. See our [Isolates Browser documentation](https://www.ncbi.nlm.nih.gov/pathogens/pathogens_help/#isolates-browser) for more information.

We provide Isolates Browser data in two tables, `ncbi-pathogen-detect.pdbrowser.isolates` and `ncbi-pathogen-detect.pdbrowser.isolate_exceptions`. 

The `ncbi-pathogen-detect.pdbrowser.isolates` (`isolates`) table contains information on all isolates that have been processed through the pipeline, while the `ncbi-pathogen-detect.pdbrowser.isolate_exceptions` (`isolate_exceptions`) provides information on isolates that entered the pipeline, but failed to process cleanly, usually because of failures in QC checks.

## MicroBIGG-E (Microbial Browser for Identification of Genetic and Genomic Elements)

MicroBIGG-E contains the results of running [AMRFinderPlus](https://www.ncbi.nlm.nih.gov/pathogens/antimicrobial-resistance/AMRFinder/) on isolate assemblies and annotations analyzed by the Pathogen Detection System once they have been deposited in GenBank. Because there is some delay caused by the GenBank submission process and some constrains on what GenBank will allow, not all assemblies in the Isolates Browser will have results in MicroBIGG-E. See our [MicroBIGG-E documentation](https://www.ncbi.nlm.nih.gov/pathogens/pathogens_help/#microbigge) for more details.

## BigQuery Cloud Console

Google provides the [BigQuery cloud console](https://cloud.google.com/bigquery/docs/bigquery-web-ui) as an easy interface to work with BigQuery tables. We have a [Getting started with BigQuery](https://www.ncbi.nlm.nih.gov/pathogens/docs/getting_started_bigquery/) page with pointers on how to use it in your own projects/accounts.

# Exercises

## Exercise 1: Connect to BigQuery and examine tables

Go to the [BigQuery console](https://console.cloud.google.com/bigquery?project=ncbi-asm-ngs-workshop) and pin the project.

First click __+ ADD DATA__<br />
![Click + ADD DATA](Project-1-add_data.png)

Then mouse over __Pin a Project__ and click __Enter project name__ <br />
![Click Enter project name](Project-1-Enter_project_name.png)

And fill in `ncbi-pathogen-detect` <br />
![Fill in ncbi-pathogen-detect](Project-1-ncbi-pathogen-detect.png)

Click the triangles and take a look at the tables using the interface. 

## Exercises 2: Examine tables and compare to web interface

Click the triangles to show the tables and click on the tables to see the structure and some example contents.

Compare to web-based views of this data:

Compare to the web interfaces for the browsers.

- Isolates Exceptions: <https://www.ncbi.nlm.nih.gov/pathogens/isolates>
	- Only shown when you search for an isolate that has an error (e.g., SAMN15546614)
- Isolates Browser: <https://www.ncbi.nlm.nih.gov/pathogens/isolates>
- MicroBIGG-E: <https://www.ncbi.nlm.nih.gov/pathogens/microbigge>

### Isolate_exceptions

Isolate exceptions only appear in the [Isolates Browser](https://www.ncbi.nlm.nih.gov/pathogens/isolates/) web interface when one of the search identifiers is included in the table. An example is [SAMN16969890](https://www.ncbi.nlm.nih.gov/pathogens/isolates/#SAMN16969890). Notice that the consequence is "Not submitted", which means it is still processed in our pipeline, but because the ANI (Average Nucleotide Identity) pipeline failed to map to the same taxon indicated by the submitter, the assembly was not submitted to GenBank.

Try this query in the console and you can see the same exception information using BigQuery:

````sql
SELECT *
FROM `ncbi-pathogen-detect.pdbrowser.isolate_exceptions`
WHERE biosample_acc = 'SAMN16969890'
````

And find out a little more using the `isolates` table.

````sql
SELECT taxgroup_name, isolate_identifiers, serovar, serotype, erd_group, computed_types
FROM `ncbi-pathogen-detect.pdbrowser.isolates`
WHERE biosample_acc = 'SAMN16969890'
````

### Isolates

#### Find the AMR genes from an isolate of interest

````sql
SELECT biosample_acc, asm_acc, target_acc, mindiff, AMR_genotypes,
    stress_genotypes, virulence_genotypes, computed_types
FROM `ncbi-pathogen-detect.pdbrowser.isolates`
WHERE biosample_acc = 'SAMN08848639'
````

Take a look at the complex fields `AMR_genotypes`, `stress_genotypes`, `virulence_types`, and `computed_types`. Note how they have multiple subfields and some have multiple rows for a single row in `isolates`.

#### Find all Salmonella Newport isolates

````sql
SELECT target_acc, biosample_acc, erd_group, computed_types
FROM `ncbi-pathogen-detect.pdbrowser.isolates`
WHERE computed_types.serotype = 'Newport'
AND taxgroup_name LIKE 'Salmonella%'
````
You should get around 32,434 isolates that were typed as Newport by SeqSero2. The number may vary because this is live data.

#### Find the most common SNP clusters for Salmonella Newport isolates

The following query will select the 5 SNP clusters with the most isolates typed as Newport by SeqSero2. Now we're getting to slightly more complex SQL. Here we use the `GROUP BY` clause and `count()` function to count the numbers of rows. Also notice that we search the field `computed_types.serotype` to get at the contents of the subfield. 

````sql
SELECT erd_group, count(*) num_newport_isolates
FROM `ncbi-pathogen-detect.pdbrowser.isolates`
WHERE computed_types.serotype = 'Newport'
    AND taxgroup_name LIKE 'Salmonella%'
GROUP BY erd_group
ORDER BY num_newport_isolates DESC
LIMIT 5
````

You should see something like: <br />
![Salmonella Newport clusters](Project-1-newport_clusters.png)
Note that the 2nd most common cluster is _null_. Those are isolates that did not cluster with other isolates in our system above the wgMLST thresholds.

#### Find isolates that are carbapenem resistant but don't have a KPC or NDM beta-lactamase

Here we search the complex fields `AST_phenotypes` and `AMR_genotypes` using the `UNNEST()` function and subqueries.

````sql
SELECT target_acc 
FROM `ncbi-pathogen-detect.pdbrowser.isolates` isolates
WHERE
(SELECT COUNT(1)
  FROM UNNEST(isolates.AST_phenotypes) 
  WHERE antibiotic LIKE '%penem' AND phenotype = 'resistant'
) >= 1
AND
(SELECT COUNT(1)
  FROM UNNEST(isolates.AMR_genotypes)
  WHERE element LIKE 'blaKPC%' OR element LIKE 'blaNDM%'
) = 0
````

####