# Activity Log

## Day One

### Outcome

It was a big struggle trying to get khmer to build and operate correctly on my Windows PC. After a few hours of wrangling with obscure error messages, I moved to the Mac. On the new machine, I managed to successfully install khmer and get it running on some sample data from [here](http://sfg.stanford.edu/samples.html). From this, I used the load-into-counting.py script to create a "count graph" file which I assume is a binary representation of a MinCount Sketch. I messed around with different memory limits in order to determine how it affects the estimated error rate. 

## Day Two

### Goals

I'm hoping to get khmer working properly inside a VirtualBox Ubuntu installation. From there, I plan on diving closer into the Python API provided by khmer and start implementing the basics of the MinCount Sketch in Java. Once this is all working satisfactorily, I'm going to familiarize myself better with the mechanics of the regularization/normalization process for eventual Java implementation. 

### Outcome

I was able to get khmer and associated tools working on a VirtualBox Ubuntu instance. From there, I was able to run the load-into-counting.py script on some brittle star genetic data. In addition to this first file, I was able to download a second sample of a different specie's DNA, but didn't have time to process it. Separately, I worked on the reading of FASTQ and FASTA files in the Java code as well as exposing an iterable format for generating k-mers from the data. I also researched into using a compact encoding for representing the k-mers as 64-bit longs and how to potentially hash them as inputs to a counting Bloom filter or a Count-Min sketch.