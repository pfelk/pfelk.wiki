# Setting Replicas to 0:

## Method 1 (easiest) 
- Amend the component template: pfelk-mappsing-ecs 
  - amend with `"number_of_replicas": "0"`

  ![Screen Shot 2022-02-21 at 8 10 02 PM](https://user-images.githubusercontent.com/16884679/155045198-14ce976f-ff58-4c6d-a315-460686887bd7.png)


## Method 2
- Create component template:
  - input the specified settings (e.g:
```
{
  "index": {
    "number_of_replicas": "0"
  }
}
```
### or
  - Navigate to 'Dev Tools' and input:
```
PUT _component_template/zeroreplicas
{
  "template": {
    "settings": {
      "index": {
        "number_of_replicas": "0"
      }
    }
  }
}
```
  - Then edit the desired index template and add the zeroreplicas component template
![Screen Shot 2022-02-21 at 8 07 49 PM](https://user-images.githubusercontent.com/16884679/155045063-944108d7-26ca-4b27-9359-d79aa91e6610.png)



Reference: https://www.elastic.co/guide/en/elasticsearch/reference/current/indices-update-settings.html