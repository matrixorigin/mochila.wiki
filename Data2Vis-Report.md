## [Data2Vis](https://hci.stanford.edu/~cagatay/projects/data2vis/data2vis-vds18.pdf) Summary
#### Introduction
- Spreadsheets are easy to use, require tradeoffs between ease of use and ease of creating more advanced plots
- Specification grammars (ggplot, vega, vegalite) are hard to learn, tedious to specify, abstraction can be hard to learn
- Specifying ALL parameters can be daunting to new data analysts
- All exist on a spectrum of verbosity vs ease of use/speed, none can achieve both, only tradeoff between the two
- Prior recommendations are based on rules, heuristics
  
- Propose training a LSTM(Long Short Term Memory) translation model on corpus of Vega-Lite visualizaton specs
- Contributions of this paper:
    - Formuate visualization design as a sequence to sequence translation problem
    - Demonstrate viability by training model and generating visualizations
    - Incorporating data2vis into web based app [http://hci.stanford.edu/~cagatay/data2vis/](http://hci.stanford.edu/~cagatay/data2vis/)

#### Problem Formulation
- Input sequence is a dataset(fields, values in JSON format(List of dictionaries, one dict for each row(yes, row)))
- Output is valid Vega-Lite visualization specification
- Model is a RNN that uses encoder-decoder model along with attention mechanism
    - Encoder is a bi-directional RNN (can see all tokens forward and backward)
    - Decoder is a RNN that computes the probability of a target sequence
    - Context Vector(Attention) is weighted average of hidden states
    - Both encoder and decoder are 2-layer with 512 LSTM units
- Found that LSTM units performed better than Gated Recurrent Units (GRU)

#### Training
- Model is trained on 4300 Vega-Lite visualization examples from 11 datasets
- Name of dataset is changed to generic name, prevent model from learning specific label names (gender, age) -> (str, num)
- Model can still learn that names such as "str" and "num" have associations, not 100% based on raw data
- Teaching model to write Vega-Lite (down to the parentheses) based on dataset
- Both input and output tokens are broken down by a per character basis
- **RNN evalutes a full dataset and creates a single vegalite output**

#### Evaluation
- To see more than a single chart for a dataset, beam search is applied, evaluating k most likely examples at each step
- all examples were valid (non-syntax error) vega-lite json fies, but some contained phantom fields, using fields that did not exist
- Phantom fields may be a result of beam search? 

#### Key Takeaways
- Through looking at the dataset, the model learned to identify and apply proper methods to str or numerical fields while writing vega-lite
- Additionally, model learned which kinds of data are commonly grouped together (learned to subset common fields such as yes/no with male/female)
- 