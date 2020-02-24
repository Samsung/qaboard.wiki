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
- [ ] [kubernetes](https://kubernetes.io/docs/tasks/) to be hype!

## Adding a new runner
1. Think about the configuration options needed for your runner.
  - Add CLI options for `qa batch --myrunner-param `in *qaboard/qa.py*, and merge them into `job_options`.
  - Add the options to your project's *qaboard.yaml*:

```yaml
runners:
  my-runner:
    option: value
```

2. Implement your runner in *qaboard/runners/my_runner.py*. It should implement a simple API:

```python
from __future__ import annotations
from typing import Optional, List, Dict, Any

from .base import BaseRunner
from .job import Job
from ..run import RunContext 

class MyRunner(BaseRunner):
  type = "my-runner"

  def __init__(self, run_context : RunContext):
    self.run_context = run_context

  # only those 2 methods are called directly right now
  @staticmethod
  def start_jobs(jobs: List[Job], job_options: Optional[Dict[str, Any]] = None, blocking=True):
      raise NotImplementedError
  @staticmethod
  def stop_jobs(jobs: List[Job], job_options: Optional[Dict[str, Any]] = None):
      raise NotImplementedError

  def start(self, blocking=True):
    raise NotImplementedError
```

3. Register the runner like the existing ones in *qaboard/runners/__init__.py*
4. Happy debugging with `qa batch --runner=my-runner`!

> Look at *local.py* and *lsf.py* for examples.
>
> Tip: you can use environment variables like `QA_RUNNER=my-runner`, `QA_MYRUNNER_OPTION`...


