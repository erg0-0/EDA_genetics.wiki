**Source**
Patient data were collected during studies conducted by Professor Adrianna Mostowska.


**Description**
In the dataset, there were obtained results categorized into three cohorts: healthy individuals, those with cleft palates, and those with dental abnormalities. 
Each row in the dataset represented a unique variant of a gene. It is noteworthy that within a single gene, each patient frequently exhibited multiple variants, which later proved significant during exploration and analysis. Most variants were silent mutations, having no impact on the encoded protein.


**Target**
Gen Name assessment
Cleft palate and hypodontia are genetic conditions that become apparent after birth. There is no need to predict whether patients has the disease or not as they are apparent. The predictive models may help to identify the disease only in the prenatal period.

**Success metrics**
High precision and real (F1-Score)

**Columns description**

<table>
<tr>
<th>Nb</th>
<th>column name</th>
<th>column description</th>
<th>Data format</th>
</tr>
<tr>
<td>1</td>
<td>sample_ID</td>
<td>Unique identifier of a sample or patient associated with a given observation or result.</td>
<td>

</td>
</tr>
<tr>
<td>2</td>
<td>Gene_Name</td>
<td>Name of the gene associated with a given observation or result. A gene is a DNA sequence that contains genetic information encoding specific traits or functions.</td>
<td>

</td>
</tr>
<tr>
<td>3</td>
<td>transcript_ID</td>
<td>Unique identifier of the transcript, which is the mRNA version encoded by a given gene.</td>
<td>

</td>
</tr>
<tr>
<td>4</td>
<td>Chrom</td>
<td>Abbreviation indicating the chromosome number on which the genetic variant is located.</td>
<td>

</td>
</tr>
<tr>
<td>5</td>
<td>Pos</td>
<td>Position on the chromosome where the genetic variant occurs.</td>
<td>

</td>
</tr>
<tr>
<td>6</td>
<td>Variant_Id</td>
<td>Unique identifier of the genetic variant.</td>
<td>

</td>
</tr>
<tr>
<td>7</td>
<td>Ref</td>
<td>Reference (original) allele of the genetic variant.</td>
<td>

</td>
</tr>
<tr>
<td>8</td>
<td>Annotated_allele</td>
<td>Observed allele found in the study.</td>
<td>

</td>
</tr>
<tr>
<td>9</td>
<td>HGVS.c</td>
<td>HGVS (Human Genome Variation Society) notation for DNA sequence level changes.</td>
<td>

</td>
</tr>
<tr>
<td>10</td>
<td>HGVS.p</td>
<td>HGVS notation for protein sequence level changes.</td>
<td>

</td>
</tr>
<tr>
<td>11</td>
<td>Zygosity</td>
<td>Indicates whether the genetic variant is homozygous (two identical alleles) or heterozygous (two different alleles).</td>
<td>

</td>
</tr>
<tr>
<td>12</td>
<td>Filter</td>
<td>Information about filters or criteria applied to the data.</td>
<td>

</td>
</tr>
<tr>
<td>13</td>
<td>1000gp_EUR_freq</td>
<td>Frequency of the genetic variant in the European population (1000 Genomes Project).</td>
<td>

</td>
</tr>
<tr>
<td>14</td>
<td>Pathogenicity</td>
<td>Assessment of the potential pathogenicity (harmfulness) of the genetic variant.</td>
<td>

</td>
</tr>
<tr>
<td>15</td>
<td>ClinVar_Alt_Info</td>
<td>Information related to the genetic variant collected from the ClinVar database, which contains information about the association of variants with diseases.</td>
<td>

</td>
</tr>
<tr>
<td>16</td>
<td>Disease</td>
<td>Disease or phenotypic trait associated with the genetic variant.</td>
<td>

</td>
</tr>
<tr>
<td>17</td>
<td>SIFT_pred</td>
<td>

Predicted harmfulness of the genetic variant according to the SIFT (Sorting Intolerant From Tolerant) tool.

* 'D': Deleterious (damaging effect)
* 'T': Tolerated
</td>
<td>

\['D' 'T' \<NA\>\]
</td>
</tr>
<tr>
<td>18</td>
<td>LRT_pred</td>
<td>

Predicted harmfulness of the genetic variant according to the LRT (Likelihood Ratio Test) tool.

* 'D': Deleterious (damaging effect)
* 'U': Unknown
* 'N': Neutral
</td>
<td>

\['D' 'U' 'N' \<NA\>\]
</td>
</tr>
<tr>
<td>19</td>
<td>MutationAssessor_pred</td>
<td>

Predicted harmfulness of the genetic variant according to the MutationAssessor tool.

* 'M': Medium
* 'H': High
* 'L': Low
* 'N': Neutral
</td>
<td>

\['M' 'H' 'L' \<NA\> 'N'\]
</td>
</tr>
<tr>
<td>20</td>
<td>FATHMM_pred</td>
<td>

Predicted harmfulness of the genetic variant according to the FATHMM tool.

* 'T': Tolerated
* 'D': Damaging (damaging effect)
</td>
<td>

\['T' 'D' \<NA\>\]
</td>
</tr>
<tr>
<td>21</td>
<td>PROVEAN_pred</td>
<td>

Predicted harmfulness of the genetic variant according to the PROVEAN (Protein Variation Effect Analyzer) tool.

* 'D': Deleterious (damaging effect)
* 'N': Neutral
</td>
<td>

\['D' 'N' \<NA\>\]
</td>
</tr>
<tr>
<td>22</td>
<td>MetaSVM_pred</td>
<td>

Predicted harmfulness of the genetic variant according to the MetaSVM tool.

* 'T': Tolerated
* 'D': Deleterious (damaging effect)
</td>
<td>

\['T' 'D' \<NA\>\]
</td>
</tr>
</table>

## Key definitions

**synonymous protein changes (silent mutations, synonymous mutations)**

In genomics this refers to changes in the DNA sequence that do not result in a change in the amino acid sequence of the encoded protein. These mutations occur in the coding region of a gene but result in a codon that still codes for the same amino acid.

For example, let's consider a hypothetical DNA sequence: **ATG GCA TAC CCG ATC GTC** .In this sequence, the codons are: **ATG** - Methionine **GCA** - Alanine **TAC** - Tyrosine **CCG** - Proline **ATC** - Isoleucine **GTC** - Valine . Now, let's say a synonymous mutation occurs at the third position of the codon 'ATG'. The new sequence becomes: **ATG GCA _TTC_ CCG ATC GTC**. Despite this change, the amino acid sequence remains the same because both 'TTC' and 'TAC' code for the amino acid Tyrosine. Therefore, this mutation is synonymous.

**HGVS.c value**

example of the Value of the column : **c.1938-154A\>G** . Explanation:

* c. - change at the coding sequence level
* n. refers to genomic sequence level.
* **1938-154** refers to the position within the DNA sequence. 1938 is the exact position and 154 is a variant located 145 nucleotides upstream before the position 1938
* **`A>G`** indicates the change itself. In this example, it suggests that at the specified position, the original nucleotide A (Adenine) has been replaced by G (Guanine).

**HGVS.p value**

In genomics, the HGVS (Human Genome Variation Society) nomenclature is a standardized system used to describe variations in DNA, RNA, and protein sequences. The HGVS variant descriptions typically consist of a prefix indicating the type of variation (e.g., c. for coding DNA, p. for protein), followed by a position or range of positions, and finally the reference and alternate alleles.

The **`HGSV.p`** notation specifically refers to protein-level variations. Here's how the p. notation is built:

example: **p.Arg123Ser**

1. **p.** The "p." prefix indicates that the following notation describes a variation at the protein level.
2. **Substitution (Protein - Position - Protein)** : Following the position, the amino acid substitution is indicated. It's represented by the wild type amino acid followed by the position number and then the mutated amino acid. For example, **p.Arg123Ser** indicates that arginine (**Arg**) at position 123 is substituted by serine (**Ser**).
3. **position**: The position refers to the amino acid position in the protein sequence where the variation occurs. It's typically represented as a number. For example, p.Arg123 would indicate that the variation occurs at the amino acid arginine (Arg) at position 123.
4. **Special cases**: Some variations may not involve a single amino acid substitution but rather involve **deletions**, **insertions**, or **complex changes**. In such cases, the notation may include additional information to describe the alteration in the protein sequence accurately.

**Homozygosity**

Homozygosity describes the condition where an individual has two identical alleles at a particular gene locus. In other words, both copies of the gene inherited from each parent are the same. Homozygosity can occur with either two copies of the same dominant allele (e.g., AA) or two copies of the same recessive allele (e.g., aa).

**Heterozygosity**: 

Heterozygosity describes the condition where an individual has two different alleles at a particular gene locus. In this case, the two alleles inherited from each parent are different. Heterozygosity can occur when an individual inherits one dominant allele and one recessive allele (e.g., Aa).

**Homo- and hetero- zygosity** 

The term "homo/heterozygosity" is not a standard term in genomics, but it could potentially refer to situations where individuals have a combination of homozygous and heterozygous genotypes across different loci in their genome. This could be relevant in studies investigating complex traits or diseases where a combination of genetic variations contributes to the phenotype.