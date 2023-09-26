# Documentation Guide

## Suggestions

* Documentation should be concise as long walls of text creates bad UX.
* Language should be simple, explicit, and unmistakable.
* Documentation uses simple vocabulary to avoid confusion.
* Every page is consistent.
    * Consistency makes finding information very easy and clean.
* The navigation should be easy to see.
    * Long or wordy navigations makes it harder to navigate through.
* Sections should be clearly labeled as what they are
* It should not overwhelm the user with unnecessary information.
* There should be pictures, icons, and notes where available to walk the user through the software.
* User should find everything they need from a simple glance.
* Things that should get users attention should be get the users attention such as using Warning or other widgets.
* There should be bullet/numbered lists where possible as they are easy to glance and grasp.
* There should be simple code examples for the user to learn how to interact with the software.
* Variable names can sometimes be confusing for a first time user because they are unsure if `data_object` is functionality or just a plain variable we made up for the example.
    * Try to use my_data_object to show that it is just an example.
* Good grammar and punctuation are always nice, but not a big deal.
* Repetition is generally okay because it helps teach and reaffirms what the user knows.
* You know your documentation is good when you can easily refer to it whenever you or anyone else is lost and it quickly makes everything very clear.
* Good documentation should be up to date
    * It would be bad if the documentation is giving the wrong advice and even worse would be if different sources are giving different information because the documentation is outdated.
* When describing nodes try to link to the page in the manual that has full text for the node and can give some more information
    * Such as using the syntax of:
```
https://pubs.acs.org/doi/suppl/10.1021/acscentsci.3c00011/suppl_file/oc3c00011_si_001.pdf#page=<PAGE NUMBER>
```
* Try to always use named arguments in your code examples, so the user is able to clearly understand the code and what each value is for
* Have comments in code examples where applicable, to better explain the code and what could be confusing
* choose good clear self-documenting names for the code examples for the user to easily understand the code
* For documenting exceptions and errors please visit [CRIPT Python SDK Exceptions wiki article](https://github.com/C-Accel-CRIPT/Python-SDK/wiki/Exceptions#exception-documentation)

### Good Examples
* Google has some of the best documentation.
    * [Google Maps API documentation](https://developers.google.com/maps/documentation/javascript/adding-a-google-map)
    * [Gmail Documentation](https://support.google.com/mail/answer/2819488?hl=en&co=GENIE.Platform%3DDesktop)
* [Atlassian BitBucket](https://www.atlassian.com/git/tutorials/using-branches/merge-conflicts)
* [Django Documentation](https://docs.djangoproject.com/en/4.1/intro/tutorial01/)
* [React Native Documentation](https://reactnative.dev/docs/button)
* [Digital Ocean Django deployment documentation](https://docs.digitalocean.com/tutorials/app-deploy-django-app/)
* [Java Docs](https://docs.oracle.com/javase/7/docs/api/java/lang/String.html) can be good too.

## [numpy style docstring](https://numpydoc.readthedocs.io/en/latest/format.html) ideal order
This is generally the ideal order to put things for [Numpy style docstrings](https://numpydoc.readthedocs.io/en/latest/format.html).

1. Short Summary
1. Extended Summary
1. Parameters
1. Returns or Yields
1. Other sections (Examples, Notes, References, etc.)
1. Warns
1. Raises

### Example
```python
def add_numbers(a, b):
    """
    Add two numbers together.

    This is the extended summary section. 
    This function is a basic example to demonstrate the proper order
    of NumPy-style docstrings. It takes two numbers, adds them, and returns the result.

    Parameters
    ----------
    a : float
        The first number to add.
    b : float
        The second number to add.

    Returns
    -------
    float
        The sum of `a` and `b`.

    Notes
    -----
    This is a simple addition function and may not handle edge cases.

    Examples
    --------
    >>> add_numbers(1, 2)
    3
    >>> add_numbers(0.5, 0.5)
    1.0

    Warns
    -----
    UserWarning
        If either of the numbers is very large, the result might not be accurate.

    Raises
    ------
    TypeError
        If input arguments are not numbers.

    """
    if not (isinstance(a, (int, float)) and isinstance(b, (int, float))):
        raise TypeError("Both arguments should be numbers")

    if abs(a) > 1e7 or abs(b) > 1e7:
        import warnings
        warnings.warn("Very large numbers detected. Result might not be accurate.", UserWarning)

    return a + b
```


<br />
<br />

## Technologies Used
* The documentation for [Python-SDK](https://github.com/C-Accel-CRIPT/Python-SDK) utilizes [Material MKDocs](https://squidfunk.github.io/mkdocs-material/).

## CI/CD
The GitHub workflow file for building of the docs and pushing it to gh-pages can be found in _.github/workflows/docs.yml_, it largely comes from the [Material MkDocs documentation regarding CI/CD](https://squidfunk.github.io/mkdocs-material/publishing-your-site/#with-github-actions)


## Files
* **_mkdocs.yml_**
  * Contains settings, plugins, theme that is used throughout the documentation
  * Contains the navigation for the whole documentation
* **_requirements_docs.txt_**
  * Contains all python packages needed for the documentation
  * GitHub actions installs all requirements.txt whenever triggered
* **_docs/_**
  * Can contain documentation written in markdown and html
  * Colors, icons, diagram, charts can be a helpful way of explaining concepts
  * in majority of places it is `::: cript.nodes.primary_nodes.project` which means to get the documentation from the docstrings of that file
* **_docs/stylesheets/extra.css_**
  * Contains the css that every page has

## Running Docs Server Locally

To run mkdocs locally follow these steps:
1. Clone [the CRIPT Python SDK repository](https://github.com/C-Accel-CRIPT/Python-SDK)
1. create and activate your virtual env
1. install this repository
    * `pip install -e .`
1. Install documentation dependencies
   * `pip install -r requirements_docs.txt`
2. Start server
   1. in the terminal type: `mkdocs serve`
   1. which should show in the terminal that documentations server is running on `http://127.0.0.1:8000/`

## CI/CD
within `.github/workflows/docs.yaml` is the workflow to build the documentation from docstrings within src/cript/ and MD files 
then push to the built html and css to [gh-pages](https://github.com/C-Accel-CRIPT/Python-SDK/tree/gh-pages) branch.
The repository is configured to listen to the [gh-pages](https://github.com/C-Accel-CRIPT/Python-SDK/tree/gh-pages) branch for any pushes. Once there has been a push to gh-pages GitHub pages deploys deploys the new changes to the repositories GitHub pages URL

## Fixing Broken Links
From past experience I've noticed that MkDocs is able to notify developers of some of the broken links, however, it is not able to find all the borken links especially if there are links within docstrings. 

### Link Tools
The tools that I have used in the past that were really helpful include:
* [screaming frog](https://www.screamingfrog.co.uk/seo-spider/)
    * Web crawler mainly used for [SEO](https://developer.mozilla.org/en-US/docs/Glossary/SEO) and will also report broken links for us to fix
* [Xenu's Link Checker](https://home.snafu.de/tilman/xenulink.html#Download)
    * Older tool that can check the website quickly and report broken links
    * [YouTube Video Tutorial](https://www.youtube.com/watch?v=5GqHIjBJdm0)
* [Python Black Formatter Online Playground](https://black.vercel.app/?version=stable&state=_Td6WFoAAATm1rRGAgAhARYAAAB0L-Wj4AqeA2RdAD2IimZxl1N_Wg09-G4C9FyvyHf8eSu8ZFVOAGXGMvIGhsS0kqoTtzx9QTpAdRK9ycPiJP9s1vEJLWNZ-bCnixUijUUmgDSPnwMA6ihcRjqa2EDi7Be9cYQdm2XoBfuQg-G2jjAlyL3H4A4zlbo7RNCkKeBWQyMk3rlPBxl9htIXjS1ah-2GFn6me4vZ9ZR3ntzxMUDjKRUexkPyvLojvej2AKUM0jhwKx0jCdv3MRgwdZ6Vx_wzF3p_GExRiIPLDa-mmEsME6fuNbr3E0ZID-a3_3lB85JEaaVbYdqXbYwsUaQqvRVG0Vq-GtjWmCBzba2dwWczD84d9NCgkz4LQLhfk2cIfZK7GJPgqGg8OaDMcJmQ-bISGvMom3ZKgFVG5yWeMizSuR3zfFfoUki2H-7sSvivjch6vB7_Fzno7rNgNc00S6JeiBXwZcjSm2mbY0Jg0oa_QeypUnI0CJMF1ED7gfcr4WOdmO0a6WIr--JMiTYndVJvFc171skd75x9iKxJwtsHu5qc5mKRUKHjEku3Js0spvInDBUHrHAhgJ7mYkomU40NLbTVnUIJ9hTMxUWqmcY_ySlH9vQFlS8xTUzQEkqKxKutwpa9zw9Tj2aoad0nFm8wQOw9OWqZWvsM8gqF3LWHX8TL3AA16FGXQwHnYEs5HHy2oVTEO_bP2q7lBySj_KjWQHSSCu63iUfy_J-47WTXxA4B9BKJ4ZEAWoll5b21X9rmrwK4izw_EIKRc6zNs8g5V6UQ6DrCVNvJi7OuPYByQnxsCezYyPV-NmKpHiwpsuwQth-uJRaxx7dozLhQg1vyMTO1SY9ecaSvjLhga1jscyQRXBxF3kqERvqci7MQ0MytxuRxOGmdydcqipV6k9iGsZHa5G4tLFk3I1VVZpmIsyxi8-9Y9EttYwf56Tc9glsDx8fcp5USoBJkEI0MnVfSk0QokHcWGAeXIF6dUWv5PMCowvUYQiw_OBGw_tRx5Pjx9o-0AuN4gALfF7rIJi8DVQvWNjszY0Di4DI-FzbBokNXxSGfQE5j2NFJTDescZxc1JAQMuM4xu7ingD_zRgbi_lGXm7V86nKLAYaySvBoBP3u5KXL7BSz_pvJE7wwdYgLBmhLjFeS2kBgJ4VFvjRXmNC3Dw2oAj5ta8zPgAA_-YJLZMhqAIAAYAHnxUAAHyMC5CxxGf7AgAAAAAEWVo=)
    * Feel free to use the [Python Black formatter](https://black.readthedocs.io/en/stable/) online live formatter, to format short snippets of code

> Before running the crawlers locally on the documentation website, I'd recommend building the site and then serving it locally not bump into any issues regarding the documentation website breaking or being slow. `mkdocs build`

> Ideally, we'd want to check all broken links in [CI](https://github.com/C-Accel-CRIPT/Python-SDK/blob/develop/.github/workflows/docs_check.yaml) and get a notification as soon as something breaks for us to fix, so there will never be a broken link in the documentation pages



## Help
If you bump into any issues while working with [Material MkDocs](https://squidfunk.github.io/mkdocs-material/) documentation software, you have a few resources you can use. Firstly, can ask questions on [this repository's discussion](https://github.com/C-Accel-CRIPT/Python-SDK/discussions) and someone from the CRIPT Python SDK team will try to help. You can also refer to [Material MkDocs repository](https://github.com/squidfunk/mkdocs-material) for expert help in Material MkDocs. They also have a [discussions](https://github.com/squidfunk/mkdocs-material/discussions), [Material MkDocs support methods](https://squidfunk.github.io/mkdocs-material/faq/sponsoring/#support), and [gitter chat for live support](https://app.gitter.im/#/room/#squidfunk_mkdocs-material:gitter.im).