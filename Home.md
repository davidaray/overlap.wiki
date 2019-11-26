## Instructions. Read Carefully.

_We will be using the honor system.  You are expected to work on your own, without the help of any of your classmates.  You may use your notes, slides, tutorials, websites, and any other resources, just not other people._

_You have until 10 am Friday (12/6/2019) to complete this exam.  I will need to have an e-mail with your answers to the questions below in my inbox on or before that time for you to receive full credit (david.4.ray@gmail.com).  For every 10 minutes after that time, you will lose 10% of your final grade on the exam.  I will use the time of receipt in my inbox as the final determination of arrival time.  Return your questions as a Word document with any figures or tables embedded. Include your name in the filename. I suggest you name your files something like JSmith.Genomics.exam2.doc. You must turn in an electronic version of your answers rather than a hard-copy. It will be examined using a plagiarism detector._

_You are free to use any resources as necessary. I also encourage you to communicate with one another using the 'general' Slack channel. I see these exams as a learning experience just as much as an evaluation. That being said, you must turn in your own work and you may not simply copy files/text among the group._ 

_### Special instructions for using HPCC. Because of the shutdown, the quanah nodes that we typically use are unavailable. You will be using my own nodes but that requires a slightly different login process. Instead of logging in to quanah.hpcc.ttu.edu, use ivy.hpcc.ttu.edu. Storage and navigation to /home/<eraider>, /lustre/work/<eraider> (this is where you've done most of your work), and /lustre/scratch/<eraider> will not be impacted. However, using qlogins will. Whereas you would normally use `qlogin -pe sm <some number of processors> -P quanah -q omni`, this option is not available during the HPCC shutdown. Instead, you can use any of three sets of nodes that I own. `qlogin -pe sm <some number of processors> -P communitycluster -q Chewie`, `qlogin -pe sm <some number of processors> -P communitycluster -q Yoda`, and `qlogin -pe sm <some number of processors> -P communitycluster -q R2D2` are all available to you. Unfortunately, the usual 30,000 processors are not available. Instead, Chewie offers 180 processors, R2D2 offers 20, and Yoda offers 40. While you should use the number of processors you need for any of your jobs, keep in mind that others will also be using them so, don't go crazy hogging processors. Also, don't forget to `exit` any qlogins you create, freeing up the processors for others._

_PLEASE keep in mind that some of these tasks may take substantial amounts of time. Get started as soon as possible._

_Pay close attention to the instructions for each section. Make sure to address all parts of each._

_Graduate students are responsible for addressing all but one of the *'d questions. Undergraduate students may choose not to respond to any two of the parts labeled with a *._

### 1. (10 pts) 

In class, three major sequencing platforms were discussed in class that make use of sequencing by synthesis. In other words, they build DNA polymers as part of the sequencing process. 

*Assuming you already have a sequencing library (a set of fragments that's ready to be put on the machine and subjected to sequencing), describe the way each of those platforms works to identify the order of bases in any given fragment from that library.

*A fourth platform was also described that does not use sequencing by synthesis. How does that one work? 

### 2. (10 pts)

Same rules as before with regard to my grandmother. In 300 words or fewer, explain what RADSeq is and how it works in terms I would understand. During that second explanation, makes sure to include a mention of how sequencing depth makes a difference in interpreting the data.

For questions 3 - XXX, raw sequence read data is available from this paper (https://www.g3journal.org/content/9/9/2791) describing the de novo assembly of a moss genome. 

### 3. (10 pts)

Create a directory at `/lustre/work/<eraider>/exam3/data`. A) Use the tools you've used previously in this class to get the raw data that was deposited for this paper in the sequence read archive (SRR8297981 and SRR8297982) Save the raw read data in the directory you just created. B) Tell me the commands you used to get the data. C) Estimate the genome size for this organism. Do this using three different k-mer sizes, k=27, k=33, and k=65). Provide the answers/results for B and C in the Word file you turn in on Friday. All other results from your work should be visible to me in a directory on HPCC at this path, /lustre/work/<eraider>/exam3/question3. 

### 4. (10 pts)

Create a directory at `/lustre/work/<eraider>/exam3/moss_genome`. Copy the genome assembly to that directory from where I've stored it, `/lustre/work/daray/exam3/moss_genome/VACF01.1.fa`. Map set of reads to a genome and annotated output sam file.

### 5. (10 pts)

Generate .vcf file using freebayes.

### 6. (10 pts)

Assembly a bacterial genome.

### 7. (10 pts)

Assembly a small eukaryotic genome

### 8. (10 pts)

Annotate sentences from paper

### 8. (10 pts)

Genome annotation questions.

### 9. (10 pts)

There is a spreadsheet linked here (http://www.myweb.ttu.edu/daray/Genomics/fragment_lengths.xlsx) that lists the 171 contigs from a genome assembly and their lengths. Using the data in the spreadsheet, calculate the N50 for this genome assembly. Explain how you got your answer.