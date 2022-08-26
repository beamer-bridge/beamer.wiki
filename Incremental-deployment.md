We need to make it easy to deploy Beamer contracts on new rollups, or redeploy on on rollups where a deployment already exists.
To that end, a split approach like the following may prove useful.

Split the deployment into the several phases:

1) deploy Resolver on L1
2) for each L2, deploy it and construct the trusted call chain (this is possible since L1 resolver is deployed by now)
3) initialize the finality periods for all chains


The new `deployments` directory structure would look like this:

```
deployments/                         
├── config                           
│   └── mainnet                      
│       └── layer1.json              
│       └── 288-boba.json                
│       └── 10-optimism.json            
│   └── rinkeby                      
│       └── layer1.json              
│       └── 28-boba.json                
│       └── 588-metis.json               
├── output                           
│   └── mainnet                      
│       └── layer1.deployment.json   
│       └── 288-boba.deployment.json     
│       └── 10-optimism.deployment.json 
│   └── rinkeby                      
│       └── layer1.deployment.json   
│       └── 28-boba.deployment.json     
```

The `config` dir is where all the deployment config files are stored, organized per layer1 chain.
The `output` dir is where all the deployment output files are stored, again, organized per layer1 chain.

Note the absence of contract ABI files. The ABI files will be obtained by another script that reads deployment file(s) and outputs ABI files. For that reason, it is important that each `.deployment.json` file has a `beamer_commit` entry, e.g.
```
beamer_commit": "3fc75ed6e281309d9c504d9794874a7f6500a5fe",
```

The overall deployment process can be split into 4 distinct actions:
  \*   | **Action**                       | **Inputs**                                                          | **Outputs**             | **Affected chains** 
----------|----------------------------------|---------------------------------------------------------------------|-------------------------|---------------------
 **1**    | deploy Resolver                  | `config (layer1.json)`                                                | `layer1.deployment.json`  | L1                  
 **2**    | deploy rollup-specific contracts | `config ($rollup.json), layer1.deployment.json`                       | `$rollup.deployment.json` | L1, L2              
 **3**    | configure trusted call chain     | `$rollup.deployment.json, layer1.deployment.json`                     |                         | L1, L2              
 **4**    | configure finality periods       | `$rollup.deployment.json, [$x.deployment.json for x in $other_rollups]` |                         | L2

