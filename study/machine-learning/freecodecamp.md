### Resource:
- https://www.youtube.com/watch?v=i_LwzRVP7bg
- https://www.youtube.com/watch?v=HZGCoVF3YvM
- https://www.youtube.com/watch?v=3dhcmeOTZ_Q
- https://www.youtube.com/watch?v=EKm0spFxFG4
- https://www.youtube.com/watch?v=72AHKztZN44


### Topics:
- Features (X) and Label (Y)
- Model Training
- Data Preparation 
    - Training Data
        - Scale
    - Test Data
    - Metrics
        - Precision - Relevance
        - Recall - Groundedness
        - Accuracy - Correctness
- KNN
    - Classification
    - Cluster Size for Classification
- Bayes Theorem 
    - P(H|E) / P(E|H) = P(H) / P(E)
    - Information flow is birectional: E -> H and H -> E
    - Stronger of H or E will win
    - P(H|E) = P(E|H).P(H)/(P(H).P(E|H)+P(H').P(E|H'))
    - P(H) -> Prior, P(E) -> Evidence, P(E|H) -> Likelihood, P(H|E) -> Posterior
    - Reference: https://www.youtube.com/watch?v=HZGCoVF3YvM   
    - Proof:

    P(A|B) = P(A ∩ B) / P(B)
    Similarly,
    P(B|A) = P(A ∩ B) / P(A)
    P(A ∩ B) = P(B|A) × P(A)
    P(A|B) = [P(B|A) × P(A)] / P(B)
    - Example:

    | Actual \ Predicted | Positive | Negative |
    |---|---|---|
    | Sick | A (TP) | B (FN) |
    | Healthy | C (FP) | D (TN) |

    P(FP) = C / Total = 0.05
    P(FN) = B / Total = 0.01
    P(Disease) = A + B / Total = 0.1

    P(Disease | Postive Test) = A / A + C = ?

    P(Disease | Postive Test) 
    = A / A + C
    = (A / Total) / ((A + C) / Total)
    = P(TP) / (A / Total + C / Total)
    = P(TP) / (P(TP) + P(FP))
    = 1 / (1 + P(FP)/P(TP))
    = 1 / (1 + P(FP)/(P(Disease) - P(FN)))
    = 1 / (1 + 0.05/(0.1 - 0.01))
    = 0.64285714285

    A + B / Total = A / Total + B / Total
    P(Disease) = P(TP) + P(FN)
    P(TP) = P(Disease) - P(FN)
- Navie Bayes Theorem: 
    - All X (Features) are independent of each other
    - **P(C|X₁, ..., Xₙ) ∝ P(C) × ∏ P(Xᵢ|C)**
- MAP
    - Maximum A Posteriori
    - Argmax P(C) × ∏ P(Xᵢ|C) among all values if i
- Regression
    - Linear
        - f(x) = mx + b [Linear Function]
        - Useful in Smooth Classfication
    - Logistic
        - f(x) = L / (1 + e^(-kx + b)) [Sigmoid Function]
        - Useful in Discrete Classfication
    - Combination
        - f(x) = g(x), x <= a and h(x),  x > a where g(x) is linear and h(x) is sigmoid function
        - Useful for Smooth and Discrete Classfication Combined
    - Other Terms:
        - Residuals : Y Distance between Predicted Data Point and Actual Data Point
        - Loss Function : Sum of all the areas of squares made from those Y Distances (Residuals) as their side
- Gradient Fescent 
    - NOT DONE. READ https://www.youtube.com/watch?v=QoK1nNAURw4

### Note:
- Intelligence
    - Data [x, y]
    - Algorithm [ f ]
    - f(x) = y, x belongs in Rx and for each x, y belongs in Ry
    - Broader the Rx and Narrower the Ry; Intelligence = Rx/Ry
    - Ability to take decision on Everything with Exactness is Intelligence
    - P (Y | X) should be close 1 for more intelligence
    - X is Pre and Y is Post
- Clustering:
    - Recursively Tile/Mine the Vector Space 
    - Classify Vector Points into Classes/Categories/Clsuters using below methods:
        - Distance Formula
        - Cosine Similarity
        - Navie Bayesian Theorem
    - Having a Max Threshold to Prevent Overfitting (Too Less Contextuatlization, Too More Generalization) [Vector Regualarization]