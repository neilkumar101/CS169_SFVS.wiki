##Sample Questionnaire page
![Sample Questionnaire page](https://scontent-2.2914.fna.fbcdn.net/hphotos-xpf1/v/t1.0-9/11044560_918597964858822_6004640975140225124_n.jpg?oh=142b434bcd51fa65c2b6197417ca0870&oe=558AEE60)
##Basic Logic
Questionnaire database is made up of a `questionnaires` table. Each query inside the `questionnaire` table is a question, and questions are linked together by answer. The Questionnaire starts out with a root question and depends on the answer chosen, the questions branch out like a tree, which will leads to different results. Here is an example of questions/answer tree:

                       'Which one came first?'
                         /                 \
                      (egg)             (chicken)
                       /                     \
         'How do you like it?'          'Which part of chicken do you like?'
          /        |        \              /         |          |        \
    (scramble)   (ssu)     (raw)      (breast)    (legs)     (wings)    (eggs)

    '...' => question
    (...) => answer

## How questions and answers and stored
`questionnaires` table:
* `id`: primary key for each question
* `question`: where the question is stored as 'string'
* `parent_id`: a reference to the parent question


'answers' table:
* `id`: primary key for each answer 
* `ans`: where answer is stored as 'string'
* `questionnaire_id`: reference to the question it belongs to
* `leads_to`: reference to the question it leads to


##How is the Questionnaire page rendered
Each time an answer is clicked, its id is passed in as `params[:ans]`. Once the questionnaire controller gets an answer_id, it can look up the next question the chosen answer leads to, as well as trace back all the q/a pair that the user has clicked through `parent_id`, `questionnaire_id`, and `leads_to`. All the q/a pairs are then stored into `@display` instance for the view to render.





  