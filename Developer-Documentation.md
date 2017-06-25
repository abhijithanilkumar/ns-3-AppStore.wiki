## Setup

### Django Application
See the `Installation` section to quickly setup the Django Application in your local system.

### Elastic Search
The project uses `django-haystack` which supports `Elastic Search 1.x` and `Elastic Search 2.x`. `Elastic Search 5.x` is not supported yet. You can use either of them to get the App Store running.

Elastic Search can be installed by following the official installation instructions in the official [website](https://www.elastic.co/downloads/elasticsearch). To quickly setup Elastic Search, follow these steps : 

1. Install the latest OpenJDK. In CentOS, the following command can be used : 
    
   ```sudo yum install java-1.8.0-openjdk.x86_64```

2. Get the `rpm/deb` package corresponding to the Elastic Search version that you choose using `wget`.

## Deployment