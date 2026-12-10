# COVID-19 Analysis: Waves, Smoothing and Development Indicators

An R / Quarto analysis of WHO COVID-19 case and death data, combined with World Bank
World Development Indicators (WDI). The analysis is in [report.qmd](report.qmd).

**Based on** a Data Science Homework Project by Jan Lorenz for the course *Data Science
Concepts and Tools* at Constructor University. The task is described in
[INSTRUCTIONS](INSTRUCTIONS.md).

## Original Work Declaration

I, Syed Tamjeed Ur Rahman, worked through this project using the
[INSTRUCTIONS](INSTRUCTIONS.md) in my own way. My work includes:

- Identifying the start, peak and end of Germany's first COVID-19 wave from daily data
- Comparing cumulative cases and deaths across Germany, Italy, France and the UK
- Writing smoothing functions (7-day averages) and using a shift-and-scale method to show
  how deaths follow cases with a delay, in the first and second waves
- Using the derivative of smoothed cases to find when the wave broke: in Germany the daily
  increase peaked on 22 March 2020, two weeks before cases peaked on 6 April 2020
- A correlation analysis of development indicators (GDP per capita, life expectancy,
  physicians per 1,000, population 65+ and others)

**Tools:** R, tidyverse, Quarto, corrplot, correlation

## License and Academic Integrity Notice

I encouage usage and adaptations of this by anyone. I encourge students
of me to build a data science portfolio and this Homework Projekt can be
part of it.

The intention of this license is to

1.  ensure that students do not accidentially or purposeful hide away
    that a large part of the work is guided by the instructions. Even
    when the instructions are open, the work you did can show mastery of
    skills.
2.  help students to be transparent about what their own original work
    is.
3.  alert future students to not blindly copy from public work of others
    to ensure learning and avoid breaching academic integrity policies.

When you worked through this project, you can keep it in its finished
form as a public repository in your portfolio or publish the HTML from
the repository, when you keep the *License and Academic Integrity* part
in the README and the INSTRUCTIONS in the repository.

### Original Work Declaration

You can replace the content of the section *Information* above by a
statement like:

*I, \[Your Name\], worked through this project using the
[INSTRUCTIONS](INSTRUCTIONS.md) in my own way. Beyond the concrete
instructions I did original work: \[…\]*

### Usage Terms for a finished project for future students

This code is made available for educational reference only. Students
currently enrolled in similar courses having this as a Homework project
must respect: - Do NOT copy code blindly for their own homework. Follow
your instructions and do it yourself. - There is nothing wrong reading
this. - Be aware that this project may differ from current assignments,
and blindly copying code not fitting to your instructions can serve as
evidence for plagiarism. - Follow your institution’s **academic
integrity policy**!

### For teachers

Feel free to use this project in your own teaching. If you modify it,
please change the first line somehow like:

*This repository is a Data Science Homework Project made by \[YOUR
NAME\] based on \[LINK TO THIS REPOSITORY\].*

The main purpose is that it does not look that I am not responsible for
your version.

I am happy to hear about your usage and modifications if you like to
notify me.
