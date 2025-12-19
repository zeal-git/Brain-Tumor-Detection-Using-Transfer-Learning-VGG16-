#BRAIN TUMOR DETECTION USING TRANSFER LEARNING(VGG16)#

OVERVIEW:
This project is based on MRI scans of brain tumor classified in 4 groups:
1. No Tumor
2. Pituitary
3. Meningioma
4. Glioma

Early detection of brain tumor is neccessary for crucial treatment before it develops into life threatning, Manual analysis by radiologists can be time-consuming. This project supports Machine Learning and Deep 
Learning to provide reliable solution to brain tumor classification. The main technique used that is "transfer learning with VGG16 model" - A Convulational Neural Network that learned image features. By fine-tuning 
VGG16 model on MRI images the model can extracts patterns for different brain tumors achieving high accuracy with limited data. To increase clarity, The proejct integrates GRAD-CAM(Gradient Weighted Class Activation
Mapping). GRAD-CAM generated heatmaps that highlights the regions of MRI scans that model focus on predictions helps doctors understand the working of model classification. 

The dataset consists of labeled MRI images categorized by tumor type, split into training and testing sets and performance is evaluated. This project serves as the foundation of further research in AI healthcare,
medical image analysis, computer based diagnosis.

Basically, This system aims to help radiologists in faster and accurate diagnosis avoiding misclassification and bringing deep learning methods with medcial imaging for designing better life-saving applications. 

DATASET: https://www.kaggle.com/datasets/ishans24/brain-tumor-dataset/data
