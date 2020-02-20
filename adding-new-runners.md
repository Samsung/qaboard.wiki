Users usually don't want to run long-running or intensive tasks on their own computer. QA-Board will try to dispatch "batches" of runs to _async task queues_. Those will handle job management, fairness...

## TODO
- [x] Make it easy to add more runner types
- [x] Add docs on how to create new runner types
- [ ] Enable tuning from the UI with runners (currently we assume we run from Samsung's infra......)


## Available Runners
- [x] Using the local computer with [joblib](https://joblib.readthedocs.io/en/latest/)
- [x] [LSF](https://www.ibm.com/support/knowledgecenter/en/SSWRJV_10.1.0/lsf_welcome/lsf_welcome.html)

## Wishlist
- [ ] [celery](http://www.celeryproject.org/) or [python-rq](https://python-rq.org/) since they are popular/easy/stable.
- [ ] [ray](https://ray.readthedocs.io/en/latest/multiprocessing.html) since it's popular for ML.
- [ ] at least one cloud-based task runner from AWS/Azure/Google?
- [ ] [kubernetes](https://kubernetes.io/docs/tasks/) to be hype

## Adding a new runner
1. Implement your runner in *qaboard/runners/my_runner.py*. It should implement a simple API:

```python
from typing import Optionnal, List, Dict, Any
from .job import Job
from ..run import RunContext 

class MyRunner():
  type = "my-runner"

  def __init__(self, run_context : RunContext):
    raise NotImplementedError
  def start(self, blocking=True, **kwargs):
    raise NotImplementedError
  @staticmethod
  def start_jobs(jobs: List[Job], job_options: Optionnal[Dict[str, Any]], blocking=True):
      raise NotImplementedError
  @staticmethod
  def stop_jobs(jobs: List[Job], job_options: Optionnal[Dict[str, Any]]):
      raise NotImplementedError
```

> You can look at *local.py* and *lsf.py* for some inspiration.

2. Register it with the others in *qaboard/runners/__init__.py*
3. Add CLI options for `qa batch --myrunner-param `in *qaboard/qa.py*, and merge them into `job_options`.


## Choosing your runner
- Either via the project's *qaboard.yaml*:
```yaml
  runners:
    default: my-runner
```
- or with `qa batch --runner=my-runner`

## How to configure your runner
- Either via the project's *qaboard.yaml*:
```yaml
runners:
  my-runner:
    parameter: value
```

- Or via the CLI options your added, `qa batch --myrunner-param X`
- Or via environment variable matching the CLI options: `QA_MYRUNNER_PARAM`


