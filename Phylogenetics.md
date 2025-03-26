# Maximum Likelihood

# Bayesian Phylogenetics

# Helpful tools

## Tree Manipulation and Conversion

- gotree allows you to easily convert between nexus, newick, and nextstrain formats and has a quick and easy docker image so you can use it anywhere: https://github.com/evolbioinfo/gotree/ 
    - Example script converting from a newick tree to a nexus tree: `singularity run docker://evolbioinfo/gotree:v0.2.8b reformat nexus -i DTA_fixed_test/example.tree > DTA_fixed_test/example.nexus`

