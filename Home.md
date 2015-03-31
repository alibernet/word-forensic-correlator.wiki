
        (c) 2015 W4C = MS Word Forensic Correlator [wor-for-cor] version 1.0.5 by robert

        W4C correlates some internal MS-word doc structures to calculate percentage of probability that
        document under test [test.doc] was edited with the same MS-word version as reference doc [ref.doc]

        usage: w4c.py [-help ][-verbosity int ][-signature csv ] -ref ref.doc test.doc

        help          ... show this usage help
        verbosity int ... optional - set level of verbosity to integer value [default 3]
        signature csv ... optional - use csv fields to calculate signature [see bellow for defaults]
        ref ref.doc   ... reference ms word document
        test.doc      ... documents under test will be correlated to reference one

        Default Signature definition:
        product.written.by-language.stamp-created.private-saved.private-created.build-saved.build-stylesheet.len^footref.off

        Signature fields available for CSV:
        signature.magic, created.env, flags.env, fib.magic, fib.ver, product.written.by, language.stamp, autotext.offset, flags.doc, fib.min, created.magic, saved.magic, created.private, saved.private, charset.doc, charset.int, saved.build, created.build, key.head.xor, text.offset, stylesheet0.off, stylesheet0.len, stylesheet.off, stylesheet.len, footref.off, footref.len

        Supported Signature fields logical operators:
        ^ = xor, | = or, & = and

        Single letters instead of descriptive keyword could be used like:
        -v = -verbosity
        -s = -signature
        -r = -ref
