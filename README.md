# SEG2102: Practical Compound Indexing in PostgreSQL 16.16 vs. MongoDB 8.0.40

Reproducibility repository for our **SEG2102 Database Management Systems** Final Assessment (Sunway University, September 2026 session).

## Group Members
* **Kaamal Eshwarr** (**23093347**)
* **Vinayk Gautham Muraly Nair** (**24154528**)
* **Lukas Meta** (**23106222**)

## Experimental Setup
* **Dataset:** Online Retail II (1,067,371 raw rows; tested on 100k, 500k, and 1M shuffled slices with `random_state=1`)
* **Engines:** PostgreSQL 16.16 & MongoDB 8.0.40
* **Environment:** Google Colab VM (Intel Xeon 2.20 GHz, 2 vCPU, 12 GB RAM, Ubuntu 24.04.5 LTS, Python 3.13.18)
* **Partial Index Cutoff:** `invoice_date >= '2011-09-10'`

## Contents
* `SEG2102_Final_Assignment_23093347_24154528_23106222.docx` - Final report
* `results.csv` - Raw benchmark measurements across all scales and setups
* `my_results.zip` - Exported benchmark archive
* `fig5_index_size.png`, `fig6_query_time.png`, `fig7_insert_time.png`, `dbms flowchart.drawio.png` - Benchmark figures and architecture diagram

## Presentation
* **Recorded Video (Unlisted):** https://youtu.be/BH32xCmLaks
