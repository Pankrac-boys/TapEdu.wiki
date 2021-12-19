# Objective
Propose architecture of our image classifier prototype, given to our hardware resources, budget, time, team size and our goal.
# Soulution
Solution proposed by me presents a sequential model and data preprocessor script to preprocess data from our dataset. Convolution layer will be included in our second version. It makes no sense to develop advanced models, if we don’t know if even the simple ones will work in our application.
## Data preprocessor
We need to preprocess our data, shipped in a compressed archive to match our needs. This is done by using python’s in-built libraries os and zipfile. We need to extract it’s content and move it to our training directory. Next phase consists of returning corresponding objects to the next script.
## Sequential model
Model consists of three layers, flatten, dense and dense. 
#TODO
## Testing and training environment
Because of our low end hardware, it is advised to test and train our model in Google Colab or similar platforms.
## Deployment
Trained and tested models will be shipped with our application. Details will be added after succesfull tests.
# Diagram
![](https://media.discordapp.net/attachments/834544068750737431/922174254261358643/Diagram.png?width=720&height=540)
# Work to be done
* Implement data preprocessor script
* Compile our sequential model and train it
* Implement testing environment and test our model on few sample images, gathered from our math class notebooks

