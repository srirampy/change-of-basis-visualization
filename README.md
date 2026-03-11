# Change of Basis Visualization (Linear Algebra)

This project provides an **intuitive visualization of basis vectors and change of basis** using Python and Matplotlib.

Understanding **change of basis** is fundamental in:

- Linear Algebra
- Machine Learning
- PCA
- Eigenvectors
- Computer Graphics
- Deep Learning

This notebook demonstrates how **the same vector can be represented using different bases**.

---

# Vector in Standard Basis

![Vector in Standard Basis](images/standard_basis.png)

In this figure we visualize a vector **v = (3,2)** using the **standard basis vectors**.

Standard basis vectors:

e₁ = (1,0)  
e₂ = (0,1)

These are the coordinate axes in 2D space.

Any vector in 2D can be written as a combination of these basis vectors.

Our vector **v** can be written as:

v = 3e₁ + 2e₂

Interpretation:

- Move **3 units along e₁ (x-axis)**
- Move **2 units along e₂ (y-axis)**

This gives the final vector **v = (3,2)**.

The red arrow represents the **actual vector v**.

---

# Vector in a New Basis

![Vector with New Basis](images/new_basis.png)

In this figure we change the coordinate system.

Instead of the standard basis, we define a **new basis**:

b₁ = (1,1)  
b₂ = (1,-1)

These vectors are **not aligned with the x and y axes**.

Now we describe the **same vector v** using this new coordinate system.

The coordinates of the vector in the new basis are:

v = 2.5 b₁ + 0.5 b₂

This means:

- Move **2.5 units along b₁**
- Move **0.5 units along b₂**

Even though the coordinates changed, the **actual vector v is still the same point in space**.

---

# Same Vector in Two Bases

![Same Vector in Two Bases](images/same_vector_two_bases.png)

This figure shows both representations together.

We represent the same vector **v** using two different bases.

Using the **standard basis**:

v = 3e₁ + 2e₂

Using the **new basis**:

v = 2.5b₁ + 0.5b₂

Both decompositions produce the **same final vector v (red)**.

The important idea:

**The vector itself does not change.  
Only its coordinates change depending on the chosen basis.**

This concept is called **Change of Basis**.

---

# Key Idea

A vector is a **geometric object**.

Coordinates depend on the **basis used to describe the vector**.

Changing the basis changes the **coordinates**, but **not the vector itself**.

---

# Applications in Machine Learning

Change of basis appears in many ML techniques:

- PCA (Principal Component Analysis)
- Eigenvector decomposition
- SVD
- Coordinate transformations
- Feature transformations

These techniques often **change the coordinate system to simplify the problem**.

---

# Technologies Used

- Python
- NumPy
- Matplotlib
- Jupyter Notebook

---

# Notebook

The notebook contains code to:

- Visualize basis vectors
- Represent vectors using different bases
- Demonstrate vector decomposition
- Show change of basis geometrically

---

# Author

Created as part of learning **Linear Algebra for Machine Learning**.
