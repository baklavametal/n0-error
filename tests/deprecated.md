Deprecated formatting helpers must still be diagnosed on ordinary enums.

```compile_fail
#![deny(deprecated)]
use n0_error::stack_error;

#[deprecated]
fn old_formatter() -> &'static str { "old" }

#[stack_error(derive)]
enum Error {
    #[error("{}", old_formatter())]
    Failure,
}
```

Allowing generated code to handle a deprecated variant must not allow user code
to construct it without a diagnostic.

```compile_fail
#![deny(deprecated)]
use n0_error::stack_error;

#[stack_error(derive)]
enum Error {
    #[deprecated]
    Old,
}

let _ = Error::Old;
```

Typed selectors for deprecated variants remain deprecated at the call site.

```compile_fail
#![deny(deprecated)]
use n0_error::{CtxResultExt, stack_error};

#[stack_error(derive, context_selectors)]
enum Error {
    #[deprecated]
    Old {
        #[error(std_err)]
        source: std::io::Error,
    },
}

let _: Result<(), Error> = Err(std::io::Error::other("old")).ctx(OldContext);
```

Selectors also inherit deprecation from their enum, while preserving the deprecation at the type use.

```compile_fail
#![deny(deprecated)]
use n0_error::{CtxResultExt, stack_error};

#[stack_error(derive, context_selectors)]
#[deprecated(note = "legacy enum")]
enum Error {
    Read {
        #[error(std_err)]
        source: std::io::Error,
    },
}

#[allow(deprecated)]
type ErrorType = Error;
let _: Result<(), ErrorType> = Err(std::io::Error::other("old")).ctx(ReadContext);
```

Unknown enum-level options are still rejected when enabling context selectors.

```compile_fail
use n0_error::StackError;

#[derive(StackError)]
#[error(context_selector)]
enum Error {
    Failed { #[error(std_err)] source: std::io::Error },
}
```
