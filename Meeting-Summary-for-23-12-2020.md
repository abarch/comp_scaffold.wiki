## To-do list
1. Praveen and Asya will reconvene on the 28th of December to discuss architectural ideas for task generator, based on the work [APT_Gen](https://arxiv.org/pdf/2007.00350v2.pdf). 
2. Maor will create a new branch and upload his code, post which Praveen will add his changes. Asya will verify this before integrating it to the main branch.
3. Asya will create a new private repository and invite the people involved to document all the changes made hereinafter. So this is the last update in this wiki.
4. Think of use cases for the system as a whole and append it to the list that would be shared by Praveen in the new repository.
5. Ponder upon the points raised in the "Takeaways" section and concoct possible solutions.

***
## Takeaways
1. Curiosity modelling prioritises exploration over exploitation by calculating changes in the squared difference of the predicted state and the real state after performing an action. The rewards are intrinsic in nature and are characterised by divergence or convergence. Diverging error informs us of actions devoid of information gain; this is the direction of exploration. There has to be a cutoff programmed to avoid over-exploration. Converging error informs us of actions which provide information; this is the direction of exploitation.
2. The methodology of training learners will be adapted from techniques that have been deployed in the book Asya sent over. The process is as follows:
> 1. Identify the notes to be played.
> 2. Identify the finger positions that have to be replicated by the learner.
> 3. Play the notes in the specified order maintaining the rhythm.
3. There are methods which suppress the need for maintaining time while teaching students how to play any instrument. This however for us is a hindrance as this allows the student to correctly position their fingers before pressing the next note. This defeats the whole idea of complexity in both space and time.
4. The task generator will provide the learner with a new piece of music every time they are able to perform well on the given piece. For the new provision, there is a need to classify how hard a piece of music is so that a harder piece can be provided to the learner. This in no way is same as the difficulty that would be faced by different learners on the same piece of music. A counter logic to this idea is that repeatedly playing the same piece of music will make it easier to play the same piece time and again. So it is possible that a learner can play harder pieces better than easier ones because they have been exposed to the harder ones before. This is yet again one of the factors that will lead to variances in the experiment. So, the questions that need to be answered are: is the order of pieces according to their difficulty levels important in the experiment? How many repetitions are needed or should be evaluated?
5. Regarding DoE for the experiment, the plausible list of factors with their levels are as follows:
> 1. Human guidance - Yes/No
> 2. Video guidance - Yes/No
> 3. Audio guidance - Yes/No
> 4. Exoskeletal guidance - Yes/No
> 5. Number of repetitions - 1 to as much time permits? This one should ideally be outside the orthogonal arrays.

Noise for the experiments are as follows:
> 1. Prior experience
> 2. Disabilities
6. There are multiple modes of calculating errors (primarily space, time and finger positioning), but we would need to adjust the scoring or reward generation based on both the errors generated because of shortcomings of the performance and the degree of complexity of the musical piece. Since repetition is at play, there is a need to penalise errors in time complexity more as the repetitions increase.
***
## Updates
1. Maor will meet us on alternative weeks till the need arises.
2. Meetings would be held every Wednesday at Indian 1530, Israeli 1200 and German 1100 unless conveyed otherwise.