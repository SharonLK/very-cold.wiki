Let's start by describing the overall hierarchy of the Kaldi project (which you will need to [download or clone/fork](http://kaldi-asr.org/doc/install.html) to use this project).

```
Kaldi\
┠─ egs\
┠─ misc\
┠─ src\
┠─ tools\
┖─ windows\
```

A full explanation of the project structure and the purpose of each directory can be seen in their [official wiki](http://kaldi-asr.org/doc/kaldi_for_dummies.html).

The folder we are interested in is `egs`, and this is where you should clone this project to using:

`git clone https://github.com/SharonLK/very-cold.git`

After cloning, `cd` to the `very-cold` directory. Upon your arrival you will notice the following structure for this project:

```
very-cold\
┠─ coldify\
┠─ conf\
┠─ data\
┠─ local\
┠─ steps\
┖─ utils\
```

The directory most important to us, the developers, is the `coldify` directory which contains many scripts to set-up data, run tests, organize and much more.