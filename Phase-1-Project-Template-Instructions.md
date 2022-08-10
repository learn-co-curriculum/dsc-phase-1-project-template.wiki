This repository is like a blueprint, providing structure for your first End of Phase Project. We suggest you base your Phase 1 project off of this repository so you can focus less on formatting and organization, and more on the _analysis and communication skills_ that will support your progress through the course. This template is designed to make your project portfolio-ready in order to impress the future employers who will review it.

## Repository Contents

Below is a list of the contents of this repository. Instructions for using them are in the next section.

```
├── .git                        <-- A hidden directory that allows Git to work by tracking changes
├── images                      <-- A directory for you to add images, including finished visualizations
│   └── .keep                   <-- A hidden file to preserve the images directory. You can delete this 
│                                   after adding images          
├── notebooks                   <-- A directory for Jupyter Notebook (.ipynb) files
│   ├── exploratory.ipynb       <-- A notebook for messy, exploratory work. If you are doing a group 
│   │                               project, we recommend that you create one of these for each group
│   │                               member to avoid merge conflicts
│   └── final.ipynb             <-- A notebook for your final work (data science audience)
├── zippedData                  <-- A directory containing zipped (compressed) data for your project
│   ├── bom.movie_gross.csv.gz
│   ├── im.db.zip
│   ├── rt.movie_info.tsv.gz
│   ├── rt.reviews.tsv.gz
│   ├── tmdb.movies.csv.gz
│   └── tn.movie_budgets.csv.gz
├── .gitignore                  <-- A hidden file that tells git to not track certain files and folders
└── README.md                   <-- A starter README for your project (business audience)
```

## Instructions For Using This Repository

### Use This Template to Create a New Repository

If you are completing the project independently, complete the steps below. For a group project, only _one team member_ should do these steps:

1. Navigate to the **<>Code** page of this repository in a new browser window or tab
2. Click the green **"Use this template"** button
3. Set the owner of the new repository to be your GitHub account
4. Type a _descriptive_ name for your new repository
   - For example, "Microsoft-Movie-Analysis" is better than "Project-1"
5. Set the repository visibility to **Public**
6. Click **"Create repository from template"**

You can also see a version of these instructions directly from Github [here](https://docs.github.com/en/repositories/creating-and-managing-repositories/creating-a-repository-from-a-template#creating-a-repository-from-a-template).

### Work in Your Repository

1. If you are doing a group project, either grant your team members edit access to your repository or have them create their own forks
2. Clone *your* repository (not this template repository) to your local computer
3. Work on the project tasks
   - Modify the `.gitignore` file to ignore large unzipped data files in the `zippedData` folder
     - We suggest you add `*.csv`,`*.tsv`, and `*.db` to the `.gitignore` file
   - Use the `notebooks` folder for exploratory Jupyter Notebook work
   - Save high-quality plots using `plt.savefig` ([documentation here](https://matplotlib.org/stable/api/_as_gen/matplotlib.pyplot.savefig.html)) and add them to the `images` folder
   - Fill in the `README.md` file as you complete different parts of the project
   - Use `git add`, `git commit`, and `git push` often to update your repo in GitHub

### Create Your Presentation

You can either wait until you have finished your Jupyter Notebook and README work to create a slide deck presentation, or you can work on it at the same time. In order to add the presentation to your repository you will need to export it as a PDF.

### Tidy Up Your Project

When you are getting close to finishing your project, make sure that:

- Your final deliverables are present and clearly identified
  - The presentation PDF should reflect the latest version
  - Avoid using file names like `final-v2.ipynb`. A better name would just be `final.ipynb` (or something more descriptive), and you can use Git to overwrite the older version(s)
- Unnecessary/unused files are deleted from the repo using `git rm`
  - You can leave the exploratory notebooks alone, but try to delete unused data and images
- All files and changes are pushed up to GitHub

### Submit Your Project

Project submission is in Canvas. Do not attempt to submit your project by creating a pull request on GitHub.