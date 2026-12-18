Okay, let's break down these AI QE recollections, flesh them out into potential questions, and provide detailed examples and solutions. This combines information from both sets of recollections you provided.

---

**Q1: Naive Bayes (NB)**

*   **Recollection Summary:** T/F question about why NB is called naive. Explain Bayes Theorem terms. Simple calculation question (link provided, numerical question mentioned possibly about fire alarms). Write NB expression, explain why naive.
*   **Potential Full Questions:**
    1.  **(T/F & Explanation):** Is the following statement True or False? "Naive Bayes is called 'naive' because it assumes the input features are statistically independent given the class." Explain your answer.
    2.  **(Bayes Theorem Terms):** State Bayes' Theorem. Clearly identify and explain each term in the formula (Posterior, Likelihood, Prior, Evidence).
    3.  **(Calculation):** Consider a scenario for detecting spam emails. We have the following probabilities derived from a training set:
        *   P(Spam) = 0.2 (Prior probability of an email being spam)
        *   P(Not Spam) = 0.8
        *   P("Offer" | Spam) = 0.6 (Likelihood of word "Offer" appearing in a spam email)
        *   P("Offer" | Not Spam) = 0.1
        *   P("Urgent" | Spam) = 0.4
        *   P("Urgent" | Not Spam) = 0.05
        Given a new email containing both words "Offer" and "Urgent", use the Naive Bayes classifier to predict whether it is Spam or Not Spam. Show your calculations.

*   **Example & Solution:**

    1.  **(T/F & Explanation):**
        *   **Answer:** True.
        *   **Explanation:** Naive Bayes is called "naive" because it makes a strong assumption that all input features are conditionally independent of each other, given the class label. That is, for a feature vector X = (x1, x2, ..., xn) and class C, it assumes `P(x1, x2, ..., xn | C) = P(x1 | C) * P(x2 | C) * ... * P(xn | C)`. This assumption simplifies the calculation of the likelihood term `P(X | C)` significantly, but it often doesn't hold true in real-world data where features can be correlated. Despite this "naive" assumption, the classifier often performs surprisingly well in practice.

    2.  **(Bayes Theorem Terms):**
        *   **Formula:** `P(C | X) = [P(X | C) * P(C)] / P(X)`
        *   **Terms:**
            *   `P(C | X)`: **Posterior Probability**. The probability of class C being true given the observed evidence X. This is what we want to calculate.
            *   `P(X | C)`: **Likelihood**. The probability of observing evidence X given that class C is true. In Naive Bayes, this is calculated using the conditional independence assumption: `P(X | C) = Π P(xi | C)`.
            *   `P(C)`: **Prior Probability**. The initial belief or probability of class C being true before observing any evidence.
            *   `P(X)`: **Evidence (or Marginal Likelihood)**. The probability of observing the evidence X. It acts as a normalization constant. In classification, since it's the same for all classes, we often ignore it when comparing posterior probabilities: `P(C | X) ∝ P(X | C) * P(C)`.

    3.  **(Calculation):**
        *   We want to compare `P(Spam | "Offer", "Urgent")` and `P(Not Spam | "Offer", "Urgent")`. We only need to compare the numerators (Likelihood * Prior).
        *   Let X = ("Offer", "Urgent").
        *   **Calculate Score for Spam:**
            `Score(Spam) = P(X | Spam) * P(Spam)`
            `= [P("Offer" | Spam) * P("Urgent" | Spam)] * P(Spam)` (Naive assumption)
            `= [0.6 * 0.4] * 0.2`
            `= 0.24 * 0.2 = 0.048`
        *   **Calculate Score for Not Spam:**
            `Score(Not Spam) = P(X | Not Spam) * P(Not Spam)`
            `= [P("Offer" | Not Spam) * P("Urgent" | Not Spam)] * P(Not Spam)`
            `= [0.1 * 0.05] * 0.8`
            `= 0.005 * 0.8 = 0.004`
        *   **Prediction:** Since Score(Spam) (0.048) > Score(Not Spam) (0.004), the Naive Bayes classifier predicts the email is **Spam**.

---

**Q2: Clustering (K-Means)**

*   **Recollection Summary:** Data points given, initial centroids given. Perform 1 iteration of K-Means and assign points to clusters. Mention of soft clustering algorithms. Discussion on K-Means limitations (outliers, non-convex, densities, round data).
*   **Potential Full Questions:**
    1.  **(K-Means Iteration):** Given the following 2D data points: A=(2,2), B=(3,2), C=(7,5), D=(8,6), E=(9,7), F=(4,6). Let the initial centroids be C1=(3,3) and C2=(8,5). Perform one iteration of the K-Means algorithm using Euclidean distance. Show:
        a) The assignment of each point to a cluster.
        b) The updated positions of the centroids C1 and C2.
    2.  **(Soft Clustering):** Name two soft clustering algorithms and briefly explain how soft clustering differs from hard clustering (like K-Means).
    3.  **(K-Means Limitations):** Briefly explain why K-Means might perform poorly on datasets with (a) significant outliers, or (b) non-convex (e.g., elongated or ring-shaped) clusters.

*   **Example & Solution:**

    1.  **(K-Means Iteration):**
        *   **Initial Centroids:** C1=(3,3), C2=(8,5)
        *   **a) Assignment Step (Calculate squared Euclidean distances):**
            *   Point A=(2,2): d(A,C1)^2 = (2-3)^2+(2-3)^2 = 1+1=2; d(A,C2)^2 = (2-8)^2+(2-5)^2 = 36+9=45. Assign A to **Cluster 1**.
            *   Point B=(3,2): d(B,C1)^2 = (3-3)^2+(2-3)^2 = 0+1=1; d(B,C2)^2 = (3-8)^2+(2-5)^2 = 25+9=34. Assign B to **Cluster 1**.
            *   Point C=(7,5): d(C,C1)^2 = (7-3)^2+(5-3)^2 = 16+4=20; d(C,C2)^2 = (7-8)^2+(5-5)^2 = 1+0=1. Assign C to **Cluster 2**.
            *   Point D=(8,6): d(D,C1)^2 = (8-3)^2+(6-3)^2 = 25+9=34; d(D,C2)^2 = (8-8)^2+(6-5)^2 = 0+1=1. Assign D to **Cluster 2**.
            *   Point E=(9,7): d(E,C1)^2 = (9-3)^2+(7-3)^2 = 36+16=52; d(E,C2)^2 = (9-8)^2+(7-5)^2 = 1+4=5. Assign E to **Cluster 2**.
            *   Point F=(4,6): d(F,C1)^2 = (4-3)^2+(6-3)^2 = 1+9=10; d(F,C2)^2 = (4-8)^2+(6-5)^2 = 16+1=17. Assign F to **Cluster 1**.
        *   **Assignments:** Cluster 1 = {A, B, F}, Cluster 2 = {C, D, E}
        *   **b) Update Step (Calculate mean of points in each cluster):**
            *   New C1 = Mean(A, B, F) = ( (2+3+4)/3, (2+2+6)/3 ) = (9/3, 10/3) = **(3, 3.33)**
            *   New C2 = Mean(C, D, E) = ( (7+8+9)/3, (5+6+7)/3 ) = (24/3, 18/3) = **(8, 6)**
        *   *(End of 1 iteration)*

    2.  **(Soft Clustering):**
        *   **Algorithms:** Fuzzy C-Means (FCM), Gaussian Mixture Models (GMM) using Expectation-Maximization (EM).
        *   **Difference:** In **hard clustering** (like K-Means), each data point belongs exclusively to exactly one cluster. In **soft clustering**, each data point has a degree of membership (a probability or fuzzy value) for *every* cluster, indicating the likelihood or strength of its association with each cluster.

    3.  **(K-Means Limitations):**
        *   **(a) Outliers:** K-Means aims to minimize the sum of squared distances within clusters. Outliers, being far from other points, can significantly pull a centroid towards them during the update step, distorting the cluster shape and potentially leading to poor clustering for the non-outlier points.
        *   **(b) Non-convex Shapes:** K-Means assumes clusters are roughly spherical (convex) and isotropic. It assigns points to the nearest centroid, effectively creating Voronoi cells as decision boundaries. This geometry makes it unable to correctly identify clusters that are elongated, ring-shaped, or have other complex, non-convex forms.

---

**Q3: Search Algorithms**

*   **Recollection Summary:** Correcting heuristics in a tree (goal h should be 0 but was 1). Applying BFS, Best-First (likely Greedy Best-First), and A* to a complex graph. Completeness of BFS/DFS/Iterative Deepening. Expression for max nodes visited.
*   **Potential Full Questions:**
    1.  **(Heuristic Correction):** Given a search state `n` and its heuristic value `h(n)=5`. The actual cheapest cost from `n` to the goal `G` is later found to be `h*(n)=7`. Is the original heuristic `h(n)` admissible? Now, consider a goal state `G` with a heuristic `h(G)=1`. Is this heuristic admissible? If not, what should `h(G)` be for admissibility? Explain the concept of admissibility.
    2.  **(Graph Search Application):** (Requires a specific graph - use the example from the previous response or imagine a moderately complex one with 5-7 nodes, varying edge costs, and heuristic values). Apply BFS, Greedy Best-First Search (using only h(n)), and A* Search (using f(n)=g(n)+h(n)) to find a path from a start node S to a goal node G in the given graph. For each algorithm, show the sequence of nodes expanded and the final path found with its cost.
    3.  **(Completeness & Complexity):** Compare BFS, DFS, and Iterative Deepening Search (IDS) in terms of:
        a) Completeness (Are they guaranteed to find a solution if one exists?).
        b) Optimality (Are they guaranteed to find the optimal solution?).
        c) Maximum number of nodes visited/stored (Time/Space Complexity in Big-O notation, defining b, d, m).

*   **Example & Solution:**

    1.  **(Heuristic Correction):**
        *   **Admissibility Definition:** A heuristic `h(n)` is admissible if, for every node `n`, `h(n)` is less than or equal to the actual cost of the cheapest path from `n` to the goal, `h*(n)`. That is, `0 <= h(n) <= h*(n)`. An admissible heuristic never *overestimates* the true cost.
        *   **h(n)=5, h*(n)=7:** Yes, `h(n)=5` is admissible because 5 <= 7.
        *   **h(G)=1:** No, this heuristic is *not* admissible. The actual cost from the goal state G to itself is `h*(G) = 0`. Since `h(G)=1` is not less than or equal to `h*(G)=0`, it violates admissibility.
        *   **Correct h(G):** For admissibility, the heuristic value of a goal state `h(G)` must be **0**.

    2.  **(Graph Search Application):** (Refer to the detailed A* example in the previous response, Q8. We can add BFS and Greedy BFS to that example).
        *   **Graph:** Same as before (S, A, B, C, D, G with costs and heuristics). S=Start, G=Goal.
        *   **BFS (Queue, expand level by level):**
            *   Queue: {S}
            *   Expand S: Queue: {A(cost=1), B(cost=4)}
            *   Expand A: Queue: {B(cost=4), C(cost=1+2=3), D(cost=1+5=6)}
            *   Expand B: Queue: {C(cost=3), D(cost=6), C(cost=4+3=7)} <- Note B->C path
            *   Expand C (from A): Queue: {D(cost=6), C(cost=7), G(cost=3+4=7)}
            *   Expand D: Queue: {C(cost=7), G(cost=7), G(cost=6+1=7)}
            *   Expand C (from B): Queue: {G(cost=7), G(cost=7), G(cost=7+4=11)}
            *   Expand G (from C via A): **Goal Found!**
            *   Expanded Order: S, A, B, C, D, C, G (or similar depending on tie-breaking)
            *   Path Found: S -> A -> C -> G, Cost: 7 (BFS finds shortest path in terms of *edges* if costs=1, here it finds *a* path, which happens to be optimal cost-wise too, but optimality is guaranteed by cost via UCS, not BFS itself unless unit costs).
        *   **Greedy Best-First Search (Priority Queue based on h(n) only):**
            *   PQ: {S(h=5)}
            *   Expand S: PQ: {B(h=3), A(h=4)} <- B has lower h
            *   Expand B: PQ: {C(h=2), A(h=4)} <- C has lower h (Path S->B->C)
            *   Expand C: PQ: {G(h=0), A(h=4)} <- G has lower h
            *   Expand G: **Goal Found!**
            *   Expanded Order: S, B, C, G
            *   Path Found: S -> B -> C -> G, Cost: 4 + 3 + 4 = 11 (Note: Greedy is fast but not optimal)
        *   **A* Search:** (See previous detailed answer Q8)
            *   Expanded Order: S, A, C, B, D, G (or similar)
            *   Path Found: S -> A -> D -> G, Cost: 1 + 5 + 1 = 7 (Optimal)

    3.  **(Completeness & Complexity):**
        *   **BFS:**
            *   a) Completeness: **Yes**, if the branching factor `b` is finite and the goal exists at a finite depth `d`.
            *   b) Optimality: **Yes**, if path costs are non-decreasing with depth (e.g., all edge costs are positive, specifically optimal if costs are uniform).
            *   c) Complexity: Time O(b^d), Space O(b^d). Max nodes visited/stored scales with the number of nodes at the goal depth.
        *   **DFS:**
            *   a) Completeness: **No**, in infinite state spaces or graphs with cycles (unless visited nodes are tracked). **Yes**, in finite state spaces without cycles or with cycle detection.
            *   b) Optimality: **No**, finds the first solution along its path, not necessarily the optimal one.
            *   c) Complexity: Time O(b^m), Space O(b*m) (m=max depth). Max nodes *visited* can be the entire space in worst case, but *stored* is only linear in depth.
        *   **IDS (Iterative Deepening Search):**
            *   a) Completeness: **Yes**, if `b` is finite and goal exists at finite depth `d`.
            *   b) Optimality: **Yes**, under the same conditions as BFS (non-decreasing path costs).
            *   c) Complexity: Time O(b^d), Space O(b*d). Combines BFS's completeness/optimality with DFS's space efficiency. Visits some nodes multiple times, but asymptotically same time as BFS because most nodes are at the bottom level. Max nodes *stored* is only linear in depth.

---

**Q4: Agents & Environments**

*   **Recollection Summary:** Determine properties (Deterministic, Episodic, Multi-Agent, +2 more) for Chess and Autonomous Cars (Yes/No). Matching definitions for agent types, properties, program/function.
*   **Potential Full Questions:**
    1.  **(Environment Properties):** Complete the following table by indicating (Yes/No) whether the property typically applies to the standard environment for the given agent. Add two more relevant properties and fill them in.

        | Property         | Chess | Autonomous Car |
        | :--------------- | :---- | :------------- |
        | Deterministic    | ?     | ?              |
        | Episodic         | ?     | ?              |
        | Multi-Agent      | ?     | ?              |
        | Fully Observable | ?     | ?              |
        | Static           | ?     | ?              |

    2.  **(Agent Type Matching):** Match the agent type (A-E) with its description (i-v):
        *   **Types:** (A) Simple Reflex Agent, (B) Model-Based Reflex Agent, (C) Goal-Based Agent, (D) Utility-Based Agent, (E) Learning Agent
        *   **Descriptions:**
            *   (i) Acts based on internal state representing the world's current state and explicitly considers goal information to choose actions.
            *   (ii) Acts based only on the current percept, ignoring the rest of the percept history, using condition-action rules.
            *   (iii) Acts to maximize an internal performance measure that quantifies desirability of world states.
            *   (iv) Can improve its performance over time by modifying its internal components based on experience.
            *   (v) Acts based on an internal state that tracks aspects of the world not evident from the current percept alone.

*   **Example & Solution:**

    1.  **(Environment Properties Table):**

        | Property                             | Chess   | Autonomous Car | Justification Notes (Not required in Yes/No answer)          |
        | :----------------------------------- | :------ | :------------- | :----------------------------------------------------------- |
        | Deterministic                        | **Yes** | **No**         | Chess rules are fixed; Car env has traffic, weather (stochastic) |
        | Episodic                             | **No**  | **No**         | Both are Sequential: Current move/action affects future states |
        | Multi-Agent                          | **Yes** | **Yes**        | Chess: Opponent; Car: Other cars, pedestrians (can be competitive/cooperative/indifferent) |
        | **Fully Observable**                 | **Yes** | **No**         | Chess board is fully visible; Car sensors are limited (occlusion, range, noise) |
        | **Static**                           | **Yes** | **No**         | Chess env only changes on agent's turn; Car env changes while agent deliberates (dynamic traffic) |
        | *Self-added properties & completion* |         |                |                                                              |

    2.  **(Agent Type Matching):**
        *   (A) Simple Reflex Agent -> **(ii)**
        *   (B) Model-Based Reflex Agent -> **(v)**
        *   (C) Goal-Based Agent -> **(i)**
        *   (D) Utility-Based Agent -> **(iii)**
        *   (E) Learning Agent -> **(iv)**

---

**Q5: Neural Networks (NN)**

*   **Recollection Summary:** Solve a NN: find output given weights. Definitions (Student-teacher knowledge distillation, GAN, CNN, RNN, why ReLU > sigmoid). Define CNN/RNN, why ReLU, SOM, Attention.
*   **Potential Full Questions:**
    1.  **(NN Forward Pass):** Consider a simple neuron with 2 inputs (x1, x2), weights (w1, w2), a bias (b), and a Sigmoid activation function `σ(z) = 1 / (1 + exp(-z))`. Given inputs `x1=0.5`, `x2=1.0`, weights `w1=0.8`, `w2=-0.2`, and bias `b=0.1`, calculate the output of the neuron.
    2.  **(Definitions):** Briefly define the following terms:
        *   Generative Adversarial Network (GAN)
        *   Convolutional Neural Network (CNN)
        *   Recurrent Neural Network (RNN)
        *   Knowledge Distillation
        *   Attention Mechanism (in NNs)
    3.  **(ReLU vs Sigmoid):** Explain two reasons why ReLU (Rectified Linear Unit) is often preferred over the Sigmoid activation function in hidden layers of deep neural networks.

*   **Example & Solution:**

    1.  **(NN Forward Pass):**
        *   Calculate the weighted sum plus bias (pre-activation value `z`):
            `z = (x1 * w1) + (x2 * w2) + b`
            `z = (0.5 * 0.8) + (1.0 * -0.2) + 0.1`
            `z = 0.4 - 0.2 + 0.1`
            `z = 0.3`
        *   Apply the Sigmoid activation function:
            `output = σ(z) = 1 / (1 + exp(-z))`
            `output = 1 / (1 + exp(-0.3))`
            `output ≈ 1 / (1 + 0.7408)`
            `output ≈ 1 / 1.7408 ≈ **0.574**`

    2.  **(Definitions):**
        *   **GAN:** A framework with two neural networks (Generator and Discriminator) that compete with each other. The Generator tries to create realistic data (e.g., images), while the Discriminator tries to distinguish between real data and the generated data. Training aims to improve both, resulting in a Generator capable of producing highly realistic outputs.
        *   **CNN:** A type of deep learning model primarily used for processing grid-like data (e.g., images). Key features include convolutional layers that apply filters to detect spatial hierarchies of features, pooling layers for downsampling, and parameter sharing for efficiency and translation invariance.
        *   **RNN:** A type of neural network designed to handle sequential data (e.g., text, time series). They have connections that form directed cycles, allowing information from previous steps in the sequence to persist and influence the processing of current steps via a hidden state.
        *   **Knowledge Distillation:** A model compression technique where a smaller "student" network is trained to mimic the behavior (soft outputs or internal representations) of a larger, pre-trained "teacher" network. This transfers knowledge from the complex model to a simpler one, aiming for similar performance with reduced size/latency.
        *   **Attention Mechanism:** A technique used in NNs (especially sequence models like Transformers) that allows the model to dynamically focus on the most relevant parts of the input sequence when producing an output. It learns weights indicating the importance of different input elements for the current task step.

    3.  **(ReLU vs Sigmoid):**
        *   **Vanishing Gradients:** Sigmoid function outputs are in the range (0, 1) and its derivative is small everywhere, especially near 0 and 1 (saturation). In deep networks, gradients are multiplied across layers during backpropagation. Small sigmoid derivatives can cause gradients to shrink exponentially, becoming vanishingly small for earlier layers, hindering learning (Vanishing Gradient Problem). ReLU's derivative is 1 for positive inputs, preventing this shrinkage for active neurons, thus facilitating training of deeper networks.
        *   **Computational Efficiency:** ReLU activation `f(x) = max(0, x)` involves a simple thresholding operation, which is computationally much cheaper than the exponential calculation required for Sigmoid `1 / (1 + exp(-x))`.
        *   **(Bonus: Sparsity):** ReLU outputs 0 for negative inputs, leading to sparser activations (not all neurons firing). This can sometimes be beneficial for representation learning and efficiency.

---

**Q6: Support Vector Machine (SVM)**

*   **Recollection Summary:** Given 2 points, find decision boundary, distance to SV (margin). Prove graphical boundary matches Lagrange method using SVs. Effect of adding new non-SV points. Write SVM optimization equation `yi(wxi+b)>=1`. Draw SVs/boundary, compute margin. Constraints: how many, type (equality/inequality), status for SVs.
*   **Potential Full Questions:**
    1.  **(Simple Linear SVM):** Consider two 1D data points: Point A: x=1 (Class +1), Point B: x=5 (Class -1).
        a) Find the equation of the decision boundary.
        b) Identify the support vectors.
        c) Calculate the margin.
        d) If a new point C: x=0 (Class +1) is added, does the decision boundary change? Why or why not?
    2.  **(Optimization Formulation):** Write down the primal optimization problem for a hard-margin linear SVM. Clearly state the objective function and the constraints.
    3.  **(Constraints & Support Vectors):** In the SVM formulation `min 0.5*||w||^2` subject to `yi(w·xi + b) >= 1` for i=1...N:
        a) How many constraints are there in total? Are they equality or inequality constraints?
        b) What is special about the constraint for a support vector? Does it hold with equality or strict inequality?

*   **Example & Solution:**

    1.  **(Simple Linear SVM):**
        *   a) **Decision Boundary:** The decision boundary in 1D is a single point midway between the two points. Midway point = (1 + 5) / 2 = 3. The decision boundary is **x = 3**. (In `w*x + b = 0` form, this is `1*x - 3 = 0`, so w=[1], b=-3, or any scaled version).
        *   b) **Support Vectors:** The points closest to the decision boundary that define the margin. Here, both **Point A (x=1)** and **Point B (x=5)** are support vectors.
        *   c) **Margin:** The distance from the decision boundary to the nearest support vector. Distance(3, 1) = 2. Distance(3, 5) = 2. The margin is the half-width, which is (5-1)/2 = 2. (Or using formula: Margin = 1/||w|| = 1/||[1]|| = 1. The total width is 2/||w||=2. Some definitions differ, clarify if needed. Often margin refers to the distance from boundary to SV, which is 2 here). Let's stick to the distance from boundary to SV = 2.
        *   d) **New Point C (x=0, Class +1):**
            *   Check if C violates the current margin or boundary. Boundary is x=3. Point C (x=0) is correctly classified as +1 (since 0 < 3, assuming w is positive). Does it violate the margin? For class +1, we need `w*x + b >= 1`. Using w=1, b=-3: `1*0 - 3 = -3`. This is *not* `>= 1`. However, our initial boundary was just geometric. Let's formalize.
            *   We need `w*1 + b >= 1` and `w*5 + b <= -1`. Boundary `w*x+b=0`. Let's assume boundary is exactly between SVs. SVs are at `w*x+b = 1` and `w*x+b = -1`.
            *   So, `w*1 + b = 1` and `w*5 + b = -1`. Subtracting: `(w*5+b) - (w*1+b) = -1 - 1` => `4w = -2` => `w = -0.5`. Substituting back: `-0.5*1 + b = 1` => `b = 1.5`.
            *   Decision boundary: `-0.5*x + 1.5 = 0` => `x = 3`. Correct.
            *   Margin boundary for +1: `-0.5*x + 1.5 = 1` => `-0.5*x = -0.5` => `x = 1`. Correct.
            *   Margin boundary for -1: `-0.5*x + 1.5 = -1` => `-0.5*x = -2.5` => `x = 5`. Correct.
            *   Now check new point C (x=0, Class +1). We need `yi(w*xi+b) >= 1`. `(+1)*(-0.5*0 + 1.5) = 1.5`. Since 1.5 >= 1, the point C is correctly classified *and* lies outside the margin boundary (x=1).
            *   **Answer:** The decision boundary **does not change** because the new point C is correctly classified and is not a support vector (it doesn't lie on or within the margin boundary `x=1`). Only support vectors define the boundary.

    2.  **(Optimization Formulation):**
        *   **Objective:** Minimize the squared norm of the weight vector (which is equivalent to maximizing the margin 2/||w||):
            `minimize (1/2) * ||w||^2`
        *   **Constraints:** Ensure all data points are correctly classified and are on or outside the correct margin boundary:
            `subject to yi * (w · xi + b) >= 1` for all i = 1, ..., N
            (Where N is the number of data points, (xi, yi) is the i-th data point and its class label (+1 or -1)).

    3.  **(Constraints & Support Vectors):**
        *   a) There are **N** constraints in total (one for each data point). They are **inequality** constraints (`>=`).
        *   b) For a support vector `xj`, the constraint holds with **equality**:
            `yj * (w · xj + b) = 1`
            This means the support vectors are the points that lie exactly on the margin boundaries.

---

**Additional Topics from Second Dump:**

*   **Decision Trees & Gini Coefficient:**
    *   **Potential Question:** Given a dataset (like the 4 features, 1 class, 20 rows mentioned), calculate the Gini impurity for the initial dataset. Then, for a specific binary split on one feature (e.g., Feature A <= threshold), calculate the Gini impurity of the two resulting subsets and the weighted Gini index for the split. Explain how Gini index is used to select the best split. Explain why a unique ID attribute (ranging 1 to 20) is generally not chosen as the root node or for splitting.
    *   **Solution Outline:**
        1.  Gini Impurity Formula: `Gini(S) = 1 - Σ [P(c|S)]^2` where P(c|S) is the proportion of class c in set S.
        2.  Calculate initial Gini for the whole dataset.
        3.  Perform the split, creating subsets S_left and S_right.
        4.  Calculate Gini(S_left) and Gini(S_right).
        5.  Calculate Weighted Gini Index for split: `(|S_left|/|S|) * Gini(S_left) + (|S_right|/|S|) * Gini(S_right)`.
        6.  Best split minimizes the Gini index.
        7.  Why ID not used: An ID attribute typically has a unique value for each instance. Splitting on ID would create pure subsets (Gini=0) for each unique ID, resulting in a perfect Gini index (0). However, this creates a tree that perfectly memorizes the training data (overfitting) and has zero predictive power for new, unseen data, as the ID values will be different. It offers no generalization. Information Gain (often used with entropy) would similarly be maximal but meaningless for generalization.

*   **Minimax:**
    *   **Potential Question:** Given a simple game tree (like tic-tac-toe partial tree or a generic one with utility values at leaf nodes), apply the Minimax algorithm to determine the optimal move for the MAX player at the root. Explain in which types of games (e.g., Chess, Backgammon, Monopoly) Minimax or its variants (like Expectiminimax) are most suitable.
    *   **Solution Outline:**
        1.  Apply Minimax recursively: At MAX nodes, choose the maximum value from children. At MIN nodes, choose the minimum value from children. Propagate values up from leaves to the root.
        2.  Suitability: Minimax is suitable for **perfect information, zero-sum, deterministic games** with two players (e.g., Chess, Checkers, Tic-Tac-Toe). Expectiminimax is needed for games with **chance elements** (e.g., Backgammon - dice rolls) or non-deterministic outcomes. Games like Monopoly involve chance, multiple players, and complex state, making direct Minimax difficult (often requires simplification or other AI techniques).

*   **Linear Classifiers / Perceptron / XOR:**
    *   **Potential Question:**
        a) True/False: A linear classifier uses a linear function of the inputs to make a classification decision.
        b) True/False: Any dataset that can be classified by a linear classifier can also be classified by a non-linear classifier.
        c) Can a single-layer Perceptron correctly classify the XOR function? Justify your answer.
    *   **Solution Outline:**
        a) **True**. The decision boundary is a hyperplane, defined by a linear equation `w·x + b = 0`.
        b) **True**. A non-linear classifier (like SVM with a non-linear kernel, or a multi-layer neural network) can learn non-linear boundaries, which includes linear boundaries as a special case.
        c) **No**. The XOR function (Output=1 if inputs are different, 0 if same) is not linearly separable. A single-layer Perceptron can only learn linear decision boundaries. Plotting the XOR inputs ((0,0)->0, (0,1)->1, (1,0)->1, (1,1)->0) shows that no single straight line can separate the points belonging to class 1 from those belonging to class 0.

This comprehensive breakdown should cover the topics mentioned in your recollections with examples and detailed explanations, providing a solid base for your QE preparation. Good luck!