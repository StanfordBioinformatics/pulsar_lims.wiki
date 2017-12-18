A **Library** object in Pulsar may only have one barcode associated to it. A barcode is represented as either a Barcode object, or a PairedBarcode object. A pooled library is represented in Pulsar through a SequencingRequest object, which can have many Libraries.

A **SequencingRequest** object represents the intention to sequence one or more Libraries together. It can have many Libraries, which would indicate a pooled library within the user's experiment (i.e. each Library has a single barcode) and the Libraries may come from unrelated experiments. A SequencingRequest has one or more SequencingRun objects. 

A **SequencingRun** indicates the sequencing center where the libraries (or library) on the SequencingRequest were sequenced, as well as the sequencing platform (i.e. Illumina MiSeq, Illumina HiSeq 4000). If the same SequencingRequest is sequenced multiple times, then it will have multiple SequencingRun objects. 

Each SequencingRun has one or more SequencingResult objects, depending on the number of Libraries on the SequencingRequest. A SequencingResult indicates where the FASTQ files are stored, as well as the read counts. 

A library can have multiple sequencing results, which would indicate that the same biological replicate and the same technical replicate is sequenced multiple times. Each time a library needs to be sequenced, a SequencingRequest object should be created. Even if the library will be sequenced on two lanes of the same Illumina flowcell, there should be two SequencingRequests created.

A SequencingRequest object has one SequencingResult object. This SequencingResult object is moreless a container of BarcodeSequencingResults. There is a BarcodeSequencingResult for each barcode in each Library on the SequencingRequest, and contains a link to the Library containing the barcode . Again, there should only be one pooled library containing several barcoded samples on the SequencingRequest, or one or more Libraries, each of which contains a single barcoded sample. 
The BarcodeSequencingResults are shown as a table on the SequencingRequest object, allowing for the user to get a summary view on the sequencing results per barcode. 