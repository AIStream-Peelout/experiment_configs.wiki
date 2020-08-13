## PR Workflow

### Goals
- Get rid of the notebooks (code at least) 
- Reduce amount of tedious retrieving of keys from Wandb and Google 
- Reduce errors associated with improper config files 
- Centrally store all configurations in a easy to use Git repo so experiments can be re-run easily
- Have the PR contain ALL the relevant info on experiments with Wandb link. 
- Automatically launch large enough cluster for huge experiments that require many resources. 

### Actual workflow 
- ML user opens a PR on `experiment_configs`. PR would include a new path which would have (i.e. covid_forecast, ):
  - /{main_dir}/master.json (which would include paths to everything else and an infrastructure_config.json (if applicable))
  - `/{main_dir}/experiment_id/flow_config.json` for flow
  - `/experiment_id/wandb_config.json` 
  - `/{main_dir}/make_config.py` python function 
  - `/{main_dir}/requirements.txt 
  - We could also allow using a existing make_config in different dir. 
- Require a review from a "repo admin". Admin would then comment run with name of cloud provider project id to run or alternatively colab. 
- This would trigger a the creation of infrastructure based on template and config file. 
- Once experiment started GH bot would comment back with a link to Wandb sweep page. 

### Code Quality
- Code tests would check that experiment parameters make sense and all params in sweep config are used in flow_config.json. 
