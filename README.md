# CHAP-compatible example of model assessment 



This example provides an example of how to do model assessment in CHAP with standard loss functions or user-defined evaluation criteria.





## Representations of Observations and Predictions







Observations and predictions are represented using a nested dataclass structure. This design choice reflects the nature of the data: each datapoint is associated with a specific time period, region, and value (which may be a single value or a set of samples).







To avoid a flat and error-prone representation, and to increase flexibility, the following structure is used:







1. **Datapoint**: Represents a single observation or prediction, containing the time period and data (e.g., a scalar or a list of samples).



2. **TimeSeries**: A dataclass that holds a list of `Datapoint` instances for a single region, ordered by time.



3. **RegionDict**: A dictionary mapping region identifiers to their corresponding `TimeSeries`.







The representation of diseasecases and error includes utility methods which also allows for supports tasks like reordering, transforming, or flattening the data.







An example of the structure for forcast data:



```python
#Forecasts

@dataclass
class Samples:
    time_period: str
    disease_case_samples: List[float]


@dataclass
class Forecast:
    predictions: List[Samples]


@dataclass
class MultiLocationForecast:
    timeseries: Dict[str,Forecast]
```


## Isolated assessment example using this data-representation



Before getting a new model to work as part of CHAP, it can be useful to develop and debug it while running it directly a small dataset.







The example can be run in isolation (e.g. from the command line) using the file isolated_asses.py:







```bash



python isolated_asses.py

```







The example uses arbitrary disease data and predictions in the nested format, then applies multiple predefined evaluators to compute various error metrics.





## Manually writing custom evaluators

Sometimes one would want to define some custom evaluation criteria. This is possible in CHAP using the previously discussed observation and prediction representation and the evaluator interface found in `evaluator.py`



### The Evaluator interface

For an evaluator to be CHAP-compatible, it needs to be a instance of the Evaluator abstract class. The abstract class consists of the following two methods:



1. **evaluate**: A method which takes true values and predictions as arguments, and returns a representation of the model’s error. 

```python

    def evaluate(self, all_truths: MultiLocationDiseaseTimeSeries, all_forecasts: MultiLocationForecast) -> MultiLocationErrorTimeSeries:
        pass

```

2. **get_name**: A method which returns the name of the evaluator

```python

    def get_name(self) -> str:
        return self.__class__.__name__
```
