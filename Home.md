[TOC]

## Как сделать, чтобы русскоязычные источники предшествовали остальным

Пакет при сортировке помещает латинские буквы перед кириллическими. Это связано с ограничениями
модуля Unicode::Collate языка Perl, на котором написан `biber` (не реализовано правило reorder). Поэтому, если вы хотите, чтобы в библиографии кириллические записи предшествовали остальным, то в качестве обходного пути можете отредактировать файл .bbl, создаваемый `biber`(переместить записи в начало списка `sortlist`), и затем запустить LaTeX.

Другой способ состоит в использовании поля `presort` с помощью следующего кода в преамбуле:

~~~
\DeclareSourcemap{
  \maps[datatype=bibtex]{
    \map{
      \step[fieldsource=langid, match=russian, final]
      \step[fieldset=presort, fieldvalue={a}]
    }
    \map{
      \step[fieldsource=langid, notmatch=russian, final]
      \step[fieldset=presort, fieldvalue={z}]
    }
  }
}
~~~

При этом в начале библиографии помещаются записи, в которых поле `langid` установлено в `russian`. Для корректной работы этого кода во всех записях исходной базы данных поле `presort` должно быть пустым, а поле `langid`, напротив, непустым. Если это не так, можно попробовать следующее усложнение:

~~~
\DeclareSourcemap{
  \maps[datatype=bibtex]{
    \map{
      \step[fieldset=langid, fieldvalue={tempruorder}]
    }
    \map[overwrite]{
      \step[fieldsource=langid, match=russian, final]
      \step[fieldsource=presort, 
        match=\regexp{(.+)}, 
        replace=\regexp{aa$1}]
    }
    \map{
      \step[fieldsource=langid, match=russian, final]
      \step[fieldset=presort, fieldvalue={az}]
    }
    \map[overwrite]{
      \step[fieldsource=langid, notmatch=russian, final]
      \step[fieldsource=presort, 
        match=\regexp{(.+)}, 
        replace=\regexp{za$1}]
    }
    \map{
      \step[fieldsource=langid, notmatch=russian, final]
      \step[fieldset=presort, fieldvalue={zz}]
    }
    \map{
      \step[fieldsource=langid, match={tempruorder}, final]
      \step[fieldset=langid, null]
    }
  }
}
~~~

Более тонкие стратегии сортировки могут потребовать более сложного кода.

## Как убрать пробелы перед двоеточием и точкой с запятой

ГОСТ определяет в качестве разделителей между различными блоками (например, между местом издания и издательством) двоеточия и точки с запятой с пробелами до и после них. Однако это требование не всегда выдерживается, и, например, в примерах к ГОСТу первый пробел отсутствует. В результате, требования стандарта по этому поводу неясны. 

В `bibatex-gost` по умолчанию в таких разделителях печатаются оба пробела. Если вы хотите, чтобы в этих случаях не выводился пробел перед двоеточием, переопределите:

~~~
\renewcommand*{\addcolondelim}{\addcolon\space}
~~~

Аналогично для точки с запятой: 

~~~
\renewcommand*{\addsemicolondelim}{\addsemicolon\space}
~~~


