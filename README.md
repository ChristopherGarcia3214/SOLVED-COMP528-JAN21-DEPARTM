Download Link: https://assignmentchef.com/product/SOLVED-COMP528-JAN21-DEPARTM

<p></p>
<p>
	<span><strong>COMP528-JAN21 DEPARTMENT: Computer Science</strong></span>
</p>
<p>
	<strong>FIRST SEMESTER EXAMINATIONS 2020/21</strong>
</p>
<p>
	Multi-Core and Multi-Processor Programming
</p>
<p>
	<span>EXPECTED TIME: 3 hours</span><br>
<span>INSTRUCTIONS TO CANDIDATES</span><br>
<span>• The exam consists of FOUR questions. You must answer ALL questions</span><br>
<span>• The expected writing time for the exam is 3 hours</span><br>
<span>• You may write your answers using a word processor (please export the document to PDF</span><br>
<span>before submitting), or you may write your answers by hand and either scan them, or take</span><br>
<span>photos of them. If you write answers by hand, then both the handwriting and the scanned</span><br>
<span>copy must be legible in order to be accepted.</span><br>
<span>• The exam will be released at 9am on Friday 30 April 2021. You will then have 24 hours in</span><br>
<span>which to prepare your answers, and the final deadline for submissions is 9am on Saturday</span><br>
<span>01 May 2021. All times and dates are BST (GMT +1).</span><br>
<span>• All answers should be combined into a single PDF that should be uploaded to the relevant</span><br>
<span>CANVAS area for the COMP528-JAN21 course 2020-2021.</span><br>
<span>• Late submissions will not be accepted.</span><br>
<span>PAPER CODE COMP528-JAN21 page 1 of 5 Continued</span><br>
<span>Question 1</span><br>
<span>1. What are the reasons for the fast development and wide use of multi-core processors? What</span><br>
<span>hardware approaches have been developed to overcome the limitations imposed by a single</span><br>
<span>core processor?</span><br>
<span>[7 marks]</span><br>
<span>2. Consider two small HPC clusters C1 and C2 where</span><br>
<span>• C1 is composed of 4 nodes with 8 processors each, and each processor has 15 cores</span><br>
<span>running at a fixed frequency of 2.5 GHz; and</span><br>
<span>• C2 is composed of 2 nodes with 12 processors each, and each processor has 20 cores</span><br>
<span>running at a fixed frequency of 2 GHz.</span><br>
<span>How you would evaluate their peak performances? Assuming 2 floating point operation per</span><br>
<span>CPU core cycle, which of the two small clusters has a better peak performance?</span><br>
<span>[5 marks]</span><br>
<span>3. In your own words, explain and comment on Amdahl’s Law and Gustafson’s observation. For</span><br>
<span>the former (i.e., Amdahl’s law), provide its equation, and define each used variable. Explain</span><br>
<span>what is meant by “speed up” and express the theoretical maximum speed-up as a function of</span><br>
<span>the serial proportion of a code.</span><br>
<span>[8 marks]</span><br>
<span>4. A serial code takes 300 minutes to run. Timing different parts of the code shows that 294 of</span><br>
<span>300 minutes are spent on a parallelisable portion of the code. Using Amdahl’s Law, how long</span><br>
<span>would it take to run a parallel version of the code on 3 cores? Assuming Amdahl’s Law is</span><br>
<span>correct, what would be the parallel efficiency on 3 cores? And what is the maximum speed-</span><br>
<span>up possible for this code on this architecture?</span><br>
<span>[5 marks]</span><br>
<span>Question 2</span><br>
<span>1. Describe the MPI Scatter and MPI Gather collectives, explaining what buffers are required</span><br>
<span>to be allocated and initialised on which process. NOTE: the description should discuss both</span><br>
<span>the high-level idea behind them, and the more practical aspects in an implementation.</span><br>
<span>[8 marks]</span><br>
<span>2. Explain what a deadlock is, provide an example of an MPI program which might result is a</span><br>
<span>deadlock, and provide a possible solution to your example (HINT: you do not have to provide</span><br>
<span>PAPER CODE COMP528-JAN21 page 2 of 5 Continued</span><br>
<span>the whole code, but just the relevant lines causing the deadlock and making clear which pro-</span><br>
<span>cesses are executing them)</span><br>
<span>[8 marks]</span><br>
<span>3. Explain what affects the time to send messages in an HPC cluster, and how a reduction pat-</span><br>
<span>tern can have a positive impact on the total wall clock time.</span><br>
<span>[5 marks]</span><br>
<span>4. Explain what is wrong in the following C code, and propose a possible solution. You can</span><br>
<span>assume that each process has the integer array x initialised, NUM is an integer provided as</span><br>
<span>input, and the number of processes is less than NUM.</span><br>
<span>MPI_comm_size(MPI_COMM_WORLD, &amp;size);</span><br>
<span>MPI_comm_rank(MPI_COMM_WORLD, &amp;myRank);</span><br>
<span>int stepSize = NUM/size;</span><br>
<span>int start = myRank*stepSize;</span><br>
<span>int finish = start + stepSize;</span><br>
<span>int global_sum=0;</span><br>
<span>int local_sum = 0;</span><br>
<span>for(i=start; i</span><finish; i++){="" <="" br=""><span>local_sum += x[i]</span><br>
<span>}</span><br>
<span>MPI_Reduce(&amp;local_sum, &amp;global_sum, 1, MPI_INT, MPI_SUM, 0, MPI_COMM_WORLD);</span><br>
<span>if(rank==0)</span><br>
<span>printf("Sum: %f", global_sum);</span><br>
<span>[4 marks]</span><br>
<span>Question 3</span><br>
<span>1. Consider the following serial C code where a, b and res are vectors (of N floats) and N is a</span><br>
<span>positive integer previously read in by the program.</span><br>
<span>res = 0.0;</span><br>
<span>for (i=N - 1; i &gt; 0; i--) {</span><br>
<span>res = res * (b[i]-a[i]);</span><br>
<span>}</span><br>
<span>PAPER CODE COMP528-JAN21 page 3 of 5 Continued</span><br>
<span>Explain how you would parallelise this using OpenMP, giving the full and exact code needed</span><br>
<span>to appropriately parallelise this loop, bearing in mind good programming practices</span><br>
<span>[5 marks]</span><br>
<span>2. Explain, via the use of an example, what is wrong in the following code, and how you would</span><br>
<span>fix it. You can assume that all variables have been initialised before the provided code (you</span><br>
<span>might want to state what their values are for your example).</span><br>
<span>#pragma omp parallel default(none) shared(NUM,A,B,x,y) private(i,j,k)</span><br>
<span>{</span><br>
<span>#pragma omp for nowait</span><br>
<span>for(i=0;i</span><num;i++) {="" <="" br=""><span>x[i] = A * x[i];</span><br>
<span>}</span><br>
<span>#pragma omp for</span><br>
<span>for(j=0;j</span><num;j++) {="" <="" br=""><span>k = NUM-j-1;</span><br>
<span>y[j] = B * x[k];</span><br>
<span>}</span><br>
<span>}</span><br>
<span>[7 marks]</span><br>
<span>3. When writing OpenMP programs, it is fundamental to understand the “scope” of variables</span><br>
<span>within a parallel region. For a given variable x, describe in words, and potentially via an</span><br>
<span>example and/or diagram, what happens in each of the following cases: (1) x is defined as</span><br>
<span>private(x), (2) x is defined as shared(x), and (3) x is defined within a reduction directive</span><br>
<span>(e.g., reduction(+:x)). [6 marks]</span><br>
<span>4. Different approaches can be taken when implementing a parallel program (e.g., shared mem-</span><br>
<span>ory vs distributed memory), each of which has its advantages and disadvantages. Provide at</span><br>
<span>least four statements about differences and/or similarities between the two main approaches</span><br>
<span>discussed in the lectures.</span><br>
<span>[7 marks]</span><br>
<span>Question 4</span><br>
<span>1. Describe, potentially with the use of diagrams, what task parallelism and data parallelism</span><br>
<span>are. Which one of these two kind of parallelism is better suited for implementation on GPUs?</span><br>
<span>PAPER CODE COMP528-JAN21 page 4 of 5 Continued</span><br>
<span>Explain you answer.</span><br>
<span>[6 marks]</span><br>
<span>2. Explain the steps you would take to implement the serial code fragment below as a parallel</span><br>
<span>operation on a GPU as a 1D CUDA kernel. You should include how to change the code to</span><br>
<span>become a CUDA kernel, including portability for invocation on any number of threads larger</span><br>
<span>than num (where there are num elements of x, y and z).</span><br>
<span>void saxpy(float *z, float A, float *x, float *y, int num)</span><br>
<span>int i;</span><br>
<span>for (i=0; i</span><num; i++)="" <="" br=""><span>{</span><br>
<span>z[i] = x[i] - A * y[i];</span><br>
<span>}</span><br>
<span>[8 marks]</span><br>
<span>3. Explain the differences of using openMP or openACC to offload part of a parallel computation</span><br>
<span>to a GPU.</span><br>
<span>[5 marks]</span><br>
<span>4. Choose one between the two “emerging technology” FPGA and Quantum Computing. De-</span><br>
<span>scribe the chosen technology and how it differs from traditional CPU computing.</span><br>
<span>[6 marks]</span></num;></num;j++)></num;i++)></finish;><span></span>
</p>

Contact Email: Contact@assignmentchef.com