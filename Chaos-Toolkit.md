### Setup

Follow the [guide](https://chaostoolkit.org/reference/usage/install/) to install the toolkit. Further, install the plugin using `pip install -U chaostoolkit-kubernetes`. Also, make sure to work inside the environment.
<br>
Discover the utility of plugin by `chaos discover chaostoolkit-kubernetes`.
Similarly for other plugins such as chaostoolkit-aws.
<br>
### How it works?

![image](https://blog.qaware.de/images/chaos-engineering/chaostoolkit.png)

<br>

Apart from Chaos toolkit sample [experiments](https://github.com/chaostoolkit/chaostoolkit-samples).
Find curated Experiments below for reference and further permutations:<br>

* [Terminate pod](../blob/main/experiments-setup/experiments/exp01-terminate-pod/INSTRUCTIONS.md) *For the purpose of delineating the steps in an experiment*

* [Autoscale pod](../blob/main/experiments-setup/experiments/exp02-autoscale-pod/INSTRUCTIONS.md) 

* [Responses Abort](../blob/main/experiments-setup/experiments/exp03-abort-responses/INSTRUCTIONS.md) 

* [Network Delay](../blob/main/experiments-setup/experiments/exp04-delay-in-network/INSTRUCTIONS.md) 

* [DOS Attack](../blob/main/experiments-setup/experiments/exp05-dos-attack-seige/INSTRUCTIONS.md) 

* [Node Drain Attack](../blob/main/experiments-setup/experiments/exp06-node-drain/INSTRUCTIONS.md) 

* [Node loss Attack](../blob/main/experiments-setup/experiments/exp07-node-loss/INSTRUCTIONS.md) 

* [Random Chaos](../blob/main/experiments-setup/experiments/exp08-random-chaos/INSTRUCTIONS.md)

**Note:** Some of the above experiments comprise a sample go microservices-based application setup. Optionally, you can use the modified book service [wiki](../blob/main/experiments-setup/sample-applications/book/book-wiki.yaml) application as well.

* [Experiment as a job](../blob/main/experiments-setup/experiments/exp-k8s-batch-job/INSTRUCTIONS.md): We can also containerize the customizations and extensions on the toolkit to be run as an image from inside the Kubernetes cluster. This allows the users to schedule the experiments by making use of the K8s jobs and assigning cron schedules.  