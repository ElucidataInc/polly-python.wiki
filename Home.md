# Asumptions

1. Sample ID and dataset ID are one to one mapped
2. We will only be dealing with TCGA mutation and trans
3. We will not be worrying about the complexities of how to get the sample ID
4. We will only be using using indexed and curated cols for creating cohorts 


# Sample code

## Sample code to make and push data into workspaces
```python

a = create_cohort(workspace_id="<workspace_id>", workspace_path="path/in/workspace", cohort_name="<human identifier name>", description="<a small description>")

def function_to_process():
    # logic for filtering the sample id
    return ["sample-id",...]

a.add_to_cohort(sample_id=function_to_process())

```

## Sample code to get the existing cohot in workspace and push the data

```python

a = get_cohort(workspace_id="<workspace_id>", workspace_path="path/in/workspace")

def function_to_process():
    # logic for filtering the sample id
    return ["sample-id",...]

a.add_to_cohort(sample_id=function_to_process())

```

## Sample code to remove a existing sample from a cohort

```python

a = get_cohort(workspace_id="<workspace_id>", workspace_path="path/in/workspace")

def function_to_process():
    # logic for filtering the sample id
    return ["sample-id",...]

a.remove_from_cohort(sample_id=['sample-id1', 'sample-id2'])

```


# Notebook samples 
1. For mutation data combine gct row metadata 
2. For trans some thing to viz

