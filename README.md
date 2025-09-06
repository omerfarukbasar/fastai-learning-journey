# Fast.ai Deep Learning Journey

## Author

**Omer Faruk Basar** - Deep Learning Enthusiast

## Overview

This repository documents my journey through the **Fast.ai "Practical Deep Learning for Coders"** course. The goal is to learn enough deep learning to solve real-world practical problems through hands-on projects and experimentation.

## Learning Environment

All training and experimentation was done **locally** using:

### Hardware
- **GPU**: NVIDIA GeForce RTX 5090 Mobile (32GB VRAM)
- **Architecture**: Blackwell (sm_120)

### Software Stack
- **Python**: 3.11
- **Deep Learning Framework**: PyTorch 2.7.0 with CUDA 12.8
- **ML Library**: Fast.ai 2.8.4
- **Environment Manager**: Miniconda
- **IDE**: Jupyter Notebooks
- **OS**: Windows 11

## Repository Structure

Each lesson from the Fast.ai course has its own project folder containing:
- Original code implementations (written by me)
- Experimentation notebooks
- Trained models and results
- Lessons learned and notes

## Projects Completed

- [ ] **Lesson 1**: Intro to Course (Cats vs Dogs, Food Classification)
- [ ] **Lesson 2**: [Coming Soon]
- [ ] **Lesson 3**: [Coming Soon]
- [ ] **Lesson 4**: [Coming Soon]
- [ ] **Lesson 5**: [Coming Soon]
- [ ] **Lesson 6**: [Coming Soon]
- [ ] **Lesson 7**: [Coming Soon]
- [ ] **Lesson 8**: [Coming Soon]

## Performance Notes

Training times are significantly faster compared to cloud platforms due to local RTX 5090 Mobile:
- **Food-101 Classification (101 classes)**: ~27 minutes locally vs ~4-6 hours on Google Colab
- **Pets Classification**: ~1 minute locally vs ~100 minutes on Google Colab

## Setup Instructions

To replicate this environment:

```bash
# Create conda environment
conda create -n fastai python=3.11
conda activate fastai

# Install PyTorch with CUDA 12.8 support
pip install torch torchvision torchaudio --index-url https://download.pytorch.org/whl/cu128

# Install Fast.ai and Jupyter
pip install fastai jupyter ipykernel

# Register kernel for Jupyter
python -m ipykernel install --user --name fastai --display-name "Python (fastai)"
```

## Learning Philosophy

This repository emphasizes:
- **Practical application** over theoretical understanding
- **Hands-on experimentation** with real datasets
- **Local development** for faster iteration and learning
- **Original code implementation** to reinforce concepts
- **Real-world problem solving** as the end goal

## Resources

- [Fast.ai Course](https://course.fast.ai/)
- [Fast.ai Book](https://github.com/fastai/fastbook)
- [PyTorch Documentation](https://pytorch.org/docs/)

---

*"The best way to learn deep learning is to build things with it."* - Jeremy Howard