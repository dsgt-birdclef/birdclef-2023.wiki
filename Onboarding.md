This page will have some useful information about navigating the repository, how to get set your environment set up, among other things.

## onboarding checklist

* Add member to DS@GT slack and ensure club dues are paid (send email to director of projects)
* Add member to weekly meeting calendar event
* Add member to GitHub org (need username)
* Add member to GCP project (need relevant email address)
* Provision GCP VM and configure IAM
* Determine first contribution to get familiar with the project

## onboarding videos

This [youtube playlist](https://www.youtube.com/playlist?list=PLaBtWXB-9Vkbrt_sgag9dNTkuTrMqOEw2) contains a few videos that might give context to get you up and running (NOTE: watch them at 2x speed).

## getting editor access to the birdclef-2023 project

Ask @acmiyaguchi for access to the GCP project.

## setting up a development VM

You'll want to set up a VM for development.
Here are a couple of reasons you might want to, even if your local machine is powerful:

- You can dynamically configure the hardware: more cpu, more memory, more gpu's. This means your host machine doesn't need to be very powerful. 
- Data is stored closer to compute. Copying the audio from object store and writing it back takes _much_ less time on a VM in the same data center.
- The development environment is consistent. You can use one of the base deep learning images that looks almost exactly to any of the other machines.

Ask @acmiyaguchi to configure a new machine for you.
This effectively creates a new instance via terraform and installs packages/drivers via ansible.
See [configuring a dev VM](https://github.com/dsgt-birdclef/birdclef-2023/tree/main/conf/ansible#configuring-a-dev-vm) for the ansible scripts to bootstrap the machine.
You may want to add your user to the `docker` group.

Then, auth into github using a new SSH key.
**Use a secure password on the SSH key**!
Everyone on the project will be able to SSH into your machine, so you want to ensure that your private key associated with your github cannot be used to push arbitrary code.
Clone the project, and get started.

I recommend using VSCode with the SSH extension, which will allow you to develop seamlessly with all the amenities you might expect locally.
It also has nice port forwarding functionality -- this is super handy on Windows.

```bash
# alternatively, set --project birdclef-2023 on each gcloud command
gcloud config set project birdclef-2023

instance=acmiyaguchi-dev

# start your instance
gcloud compute instances start ${instance}

# configure ssh in your ~/.ssh/config to use a simple host name
gcloud compute config-ssh 

# stop your instance when you're done
gcloud compute instances stop ${instance}
```

## Docker Setup

Within a terminal of your VM, run:
```
sudo usermod -aG docker $USER
newgrp docker
```
Then restart your VM instance and reconnect following the steps above. 

Finally, authenticate against the artifacts repository within your VM:
```
gcloud auth configure-docker us-central1-docker.pkg.dev
```

## papers

For a brief overview of the competition and prior art, here are the recommended papers to read.

- Overview of BirdCLEF 2022: Endangered bird species
recognition in soundscape recordings
    - https://ceur-ws.org/Vol-3180/paper-154.pdf
- BirdNET: A deep learning solution for avian diversity monitoring
    - https://www.sciencedirect.com/science/article/pii/S1574954121000273
- Improving Bird Classification with Unsupervised Sound Separation
    - https://arxiv.org/abs/2110.03209

To catch up on transformers and other sequential models, here are some papers to get you started. 
For those who are unfamiliar with sequential models I would start reading from top to bottom. 
Most of the following material is from the Deep Learning Class in OMSCS.

- Sequential Modeling: Recurrent and Recursive Nets
  - https://www.deeplearningbook.org/contents/rnn.html
- LSTM Video (LSTM was created to help with the vanishing gradient problem)
  - https://www.youtube.com/watch?v=8HyCNIVRbSU
- Attention is All you need
  - https://arxiv.org/pdf/1706.03762.pdf
- The Illustrated Transformer
  - http://jalammar.github.io/illustrated-transformer
- Bert: Pre-training of Deep Bidirectional Transformers for Language Understanding
  - https://arxiv.org/pdf/1810.04805.pdf
- Language Models are Few-Shot Learners
  - https://arxiv.org/pdf/2005.14165.pdf


For more Hands-On Tutorials, PyTorch, and PyTorch Lightning provide great hands-on explanations and examples for Deep Learning and Sequential Models. These tutorials are useful for their examples of how these models work, and how to implement them.  

- Deep Learning and Transformers:
  - Pytorch Lightning: https://pytorch-lightning.readthedocs.io/en/latest/notebooks/course_UvA-DL/05-transformers-and-MH-attention.html
    - This link is for Tutorial 5. The entire Tutorial Set (adapted from the course Lecture notes of a University of Amsterdam Deep Learning course) is very helpful for Deep Learning in general. 
  - Pytorch:
    - https://pytorch.org/tutorials/beginner/nlp/sequence_models_tutorial.html
    - https://pytorch.org/tutorials/beginner/transformer_tutorial.html



