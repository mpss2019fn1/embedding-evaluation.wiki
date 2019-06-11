## Test Configuration

### Schema
```yaml
definitions:

  configuration:
    type: object
    required:
      - task_configurations
      - tests
    properties:
      task_configurations:
        type: array
        items:
          $ref: '#/definitions/task_configuration'
      tests:
        type: array
        items:
          $ref: '#/definitions/category'
        
  task_configuration:
    type: object
    required:
      - enabled
    properties:
      enabled:
        type: boolean      
  
  category:
    type: object
    required:
      - enabled
      - tasks
      - categories
    properties:
      enabled:
        type: boolean
      tasks:
        type: array
        items:
          $ref: '#/definitions/task'
      categories:
        type: array
        items:
          $ref: '#/definitions/category'
  
  task:
    type: object
    required:
      - name
      - metric
      - test_set
    properties:
      name:
        type: string
      metric:
        type: string
        enum: [cosine, euclidean]
      test_set:
        type: string
        description: Path to local test-set file.
```

### Example

```yaml
configuration:
    task_configurations:
        - similarity:
            enabled: true
        - analogy:
            enabled: true
        - neighborhood:
            enabled: false
        - outlier_detection:
            enabled: true
    tests:
        - {{category_name_#1}}:
            enabled: true
            tasks:
                - similarity:
                    name: {{similarity_task_name_#1}}
                    metric: cosine
                    test_set: {{path_to_test_set_#1}}
                - similarity:
                    name: {{similarity_task_name_#2}}
                    metric: euclidean
                    test_set: {{path_to_test_set_#2}}
                - analogy:
                    name: {{analogy_task_name_#1}}
                    metric: cosine
                    test_set: {{path_to_test_set_#3}}
            categories:
                - {{sub_category_name_#1}}:
                    enabled: false
                    tasks:
                        - neighborhood:
                            name: {{neighborhood_task_name_#1}}
                            metric: euclidean
                            test_set: {{path_to_test_set_#4}}
                    categories:
                - {{sub_category_name_#2}}:
                    enabled: true
                    tasks:
                        - outlier_detection:
                            name: {{outlier_detection_task_name_#1}}
                            metric: cosine
                            test_set: {{path_to_test_set_#5}}
                    categories:
        - {{category_name_#2}}:
            enabled: false
            tasks:
            categories:
                - {{sub_category_name_#3}}:
                    enabled: true
                    tasks:
                        - similarity:
                            name: {{similarity_task_name_#3}}
                            metric: euclidean
                            test_set: {{path_to_test_set_#6}}
                    categories:


```