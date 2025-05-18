# Workflow 
![explain](https://github.com/user-attachments/assets/9375bfa1-dde6-46ba-8101-b2657675e273)
Description
Experiment Runner: Initiates and orchestrates the entire execution process.

Helm Deploy: Deploys the System Under Test (SUT) onto the Kubernetes cluster.

Tracker & Workload: Captures energy and performance data during actual workload execution.

Prometheus/Kepler: Collects system metrics such as energy usage and resource utilization.

Analysis: The resulting CSV data is analyzed using Jupyter or similar tools.

# deploy(experiment: Experiment) – the orchestrator
This is the only public function; the CLI (run.py) calls it once per experiment.

Workflow of deployer

deploy():

    1 load_kube_config()                    # fail fast if kubectl cannot see a cluster    2 create_namespace_if_not_exists()
    3 check_labeled_node_available()       # must find ≥1 node with label scaphandre=true
    4 ensure_helm_requirements()           # add helm repos & install kube-prometheus + kepler
    5 start_port_forward()                 # 9090→Prometheus pod in the experiment ns

    6 patch_helm_deployment_for_experiment()
    7 deploy_helm_chart()                  # helm install teastore …

    8 wait_until_services_ready()          # block until all critical services are Ready
    9 if experiment.autoscaling: AutoscalingDeployer.setup_autoscaling()


On success it prints “Deployment complete. You can now run the experiment.”