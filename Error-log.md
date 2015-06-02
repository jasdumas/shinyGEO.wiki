#### Explanation: 

From the GEO Accession web page, if the table doesn't include "Gene Symbol" the current code won't be able to match the platforms up [6/1/2015]

`Error in Table(getGEO(Platforms()[platformIndex()])) : 
  error in evaluating the argument 'object' in selecting a method for function 'Table': Error in if (GSEMatrix & geotype == "GSE") { : argument is of length zero`

`Error in colnames(platInfo()) : 
  error in evaluating the argument 'x' in selecting a method for function 'colnames': Error in Table(getGEO(Platforms()[platformIndex()])) : 
  error in evaluating the argument 'object' in selecting a method for function 'Table': Error in if (GSEMatrix & geotype == "GSE") { : argument is of length zero`

#### Explanation: 

Not sure yet [6/1/2015]

`Error in which(sapply(data, is.numeric)) : 
  argument to 'which' is not logical`